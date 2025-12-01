# Running CI Locally

## Quick Validation (Recommended for Daily Use)

Run the same commands as CI in your local environment:

```bash
pnpm ci:local
```

This executes:
- `pnpm install` - Install dependencies
- `pnpm run lint` - Run linter
- `pnpm run build` - Build project
- `pnpm run test -- --coverage` - Run tests with coverage

**Time**: ~30 seconds
**Use when**: During development, before commits

## Full CI Simulation with Act (Optional)

For exact GitHub Actions environment simulation using [Act](https://github.com/nektos/act).

### Requirements

- **Docker**: Act uses Docker to run workflows in containers
  - [Install Docker Desktop](https://www.docker.com/products/docker-desktop) for your platform
  - Ensure Docker is running before using Act

### Installation

1. Install act using one of these methods:

   **GitHub CLI (recommended if you have gh installed):**
   ```bash
   gh extension install nektos/gh-act
   ```
   After installation, use `gh act` instead of `act`.

   **Package managers:**
   ```bash
   # macOS
   brew install act

   # Linux
   curl https://raw.githubusercontent.com/nektos/act/master/install.sh | sudo bash

   # Windows (using Chocolatey)
   choco install act-cli

   # Windows (using Scoop)
   scoop install act
   ```

2. Verify Docker is running:
   ```bash
   docker ps
   ```

### Usage

Run the workflow:
```bash
pnpm ci:act
```

**Note**: If you installed act via GitHub CLI, you may need to create an alias since the npm script calls `act` directly:
```bash
# Add to your shell profile (~/.bashrc, ~/.zshrc, etc.)
alias act='gh act'
```

**Time**: ~2-3 minutes (first run downloads Docker images)
**Use when**: Before PRs, after workflow changes, investigating CI-specific issues

For more detailed information, see the [Act documentation](https://nektosact.com).
