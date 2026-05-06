# PieraCoin

PieraCoin is an enterprise-grade blockchain implementation with a three-tier security architecture designed for high availability on cloud platforms.

## Project Structure

- `pieracoin/` - Go backend server
- `apps/` - Python client applications (admin panel, user wallet)
- `discord_bot/` - Discord bot for economy and games
- `docs/` - Documentation
- `scripts/` - Release scripts

## Quick Start

See [docs/README.md](docs/README.md) for detailed setup instructions.

## Uploading to GitHub

1. Create a new repository on GitHub (https://github.com/new)
2. Run these commands:

```bash
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git branch -M main
git push -u origin main
```

## Deployment to Oracle Cloud

Since you have an Oracle Cloud server created:

1. SSH into your OCI instance
2. Install Git: `sudo yum install git` (or apt for Ubuntu)
3. Clone the repository: `git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git`
4. Follow the setup instructions in [docs/README.md](docs/README.md)
5. For production, consider using Docker: `docker build -t pieracoin .` in the pieracoin/ directory

## License

MIT License