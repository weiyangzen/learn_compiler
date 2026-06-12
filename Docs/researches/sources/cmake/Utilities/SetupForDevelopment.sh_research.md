# Research: sources/cmake/Utilities/SetupForDevelopment.sh

## Purpose
This shell entry point bootstraps a developer checkout for CMake’s workflow. It chains the vendored `Utilities/GitSetup` helpers, sets a default pull/rebase policy for the `master` branch, and records a setup version in Git config so hooks can detect stale local setup.

## Important APIs/Data Structures
- `cd "${BASH_SOURCE%/*}/.."` relocates execution to the repository root relative to the script location.
- `Utilities/GitSetup/setup-user`, `setup-hooks`, and `tips` are the three operational subcommands it delegates to in sequence.
- `SetupForDevelopment_VERSION=2` is the local compatibility stamp written into `git config hooks.SetupForDevelopment`.
- The script uses Git config keys `rebase.stat`, `branch.master.rebase`, and `hooks.SetupForDevelopment` as its persistent state.

## Control Flow
- The script changes directory to the repo root and then short-circuits on failure because each command is chained with `&&`.
- It runs the user setup helper, prints a blank line, runs the hook setup helper, prints another blank line, and finally prints Git workflow tips.
- After the helper scripts succeed, it writes Git configuration that makes `master` rebase by default and records the setup schema version for hook-side checks.

## Dependencies
- It depends on Bash, Git, and the vendored `Utilities/GitSetup/*` programs being present and executable.
- Its behavior also depends on Git using the same local repository that the initial `cd` resolves to.

## Integration Points
- This file is the thin wrapper tying the vendored Git setup toolkit into the main repository onboarding workflow.
- The `hooks.SetupForDevelopment` config key is an explicit integration contract with pre-commit or other Git hooks that want to refuse stale setup versions.

## Risks
- The script hard-codes `branch.master.rebase`, so a repository that later migrates its primary branch naming convention would need a matching update here.
- Because all helper calls are chained, a failure in any one setup step prevents later configuration writes, leaving the checkout partially initialized.

## Test/Build Signals
- Successful helper execution and the presence of the expected Git config values are the primary validation signals.
- There are no built-in assertions beyond shell command exit status.
