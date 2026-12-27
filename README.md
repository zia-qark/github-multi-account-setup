# GitHub Multi-Account Setup

**Manage multiple GitHub accounts on a single machine using SSH authentication.**

## Overview

Developers often maintain separate GitHub accounts for personal projects, professional work, and organization contributions.

Switching between accounts can become confusing when Git uses shared credentials or the wrong SSH identity.

This project documents a clean approach to configuring and using multiple GitHub accounts simultaneously through SSH keys and host aliases.

## 🎯 Objective

Simplify GitHub account management by allowing developers to:

- Use personal and business GitHub accounts on one computer.
- Configure a separate SSH key for each account.
- Authenticate with the intended GitHub account for each repository.
- Push and pull without repeatedly switching GitHub credentials.
- Maintain separate commit identities for personal and professional projects.

## ⚙️ How It Works

The setup uses:

1. **SSH keys** – Separate authentication keys for each GitHub account.
2. **SSH config** – Defines custom host aliases.
3. **Git remotes** – Connect each repository to the intended account.
4. **Git identity configuration** – Controls commit author name and email.

## 🏗️ Example Configuration

### Personal account

```sshconfig
Host github-personal
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal
    IdentitiesOnly yes
```

### Business account

```sshconfig
Host github-business
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_business
    IdentitiesOnly yes
```

## 🔗 Repository Remote Examples

Personal repository:

```bash
git remote set-url origin git@github-personal:USERNAME/REPOSITORY.git
```

Business repository:

```bash
git remote set-url origin git@github-business:USERNAME/REPOSITORY.git
```

## 🧪 Authentication Testing

Test your personal account:

```bash
ssh -T git@github-personal
```

Test your business account:

```bash
ssh -T git@github-business
```

Each connection should authenticate with its corresponding GitHub username.

## 💻 Supported Environment

- Windows
- Linux
- macOS
- Git
- OpenSSH
- GitHub

Configuration paths and SSH key handling may differ between operating systems.

## 🔐 Security Best Practices

- Never upload private SSH keys to GitHub.
- Add only public keys (`.pub`) to GitHub.
- Keep account credentials separate.
- Review repository remotes before pushing.
- Use appropriate permissions for business repositories.

## 📚 Learning Outcome

This project demonstrates practical Git, SSH authentication, repository management, and multi-account configuration.

## 🤝 Contributions

Suggestions, improvements, and contributions are welcome.

## Maintained by

**[QARK](https://github.com/zia-qark)**

*Learn. Experiment. Invent. Build.*
