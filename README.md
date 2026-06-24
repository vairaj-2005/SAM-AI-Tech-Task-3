# Docker Container Setup

## Objective
Install Docker, create a Dockerfile, build a Docker image, and run a container.

## Files
- Dockerfile
- index.html

## Commands Used

```bash
docker build -t my-web-app .
docker run -d -p 8081:80 --name my-web-container my-web-app
docker ps
docker images
