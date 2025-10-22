# ---------- Provider Configuration ----------
provider "aws" {
  region = "us-east-1"  # Change to your desired region
}

# ---------- Key Pair (Optional) ----------
# Replace with your own public SSH key path
resource "aws_key_pair" "my_key" {
  key_name   = "my-terraform-key"
  public_key = file("~/.ssh/id_rsa.pub")
}

# ---------- Security Group ----------
resource "aws_security_group" "allow_ssh" {
  name        = "allow_ssh"
  description = "Allow SSH inbound traffic"

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"] # Open to all, restrict in production
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# ---------- EC2 Instance ----------
resource "aws_instance" "ubuntu_server" {
  ami           = "ami-0c7217cdde317cfec" # Ubuntu 22.04 LTS (us-east-1)
  instance_type = "t2.micro"
  key_name      = aws_key_pair.my_key.key_name
  security_groups = [aws_security_group.allow_ssh.name]

  tags = {
    Name = "Ubuntu-Terraform-Instance"
  }
}

# ---------- Output ----------
output "instance_public_ip" {
  description = "Public IP of the EC2 instance"
  value       = aws_instance.ubuntu_server.public_ip
}

