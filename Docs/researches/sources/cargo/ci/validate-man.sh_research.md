# Research: sources/cargo/ci/validate-man.sh

## Purpose
This script ensures generated Cargo manpages are checked in and up to date. It is a repository cleanliness validator for documentation-derived artifacts.

## Important APIs/Data Structures
- Tracks three path groups: `src/doc`, `crates/mdman/doc`, and `src/etc/man`.
- Uses `git status --porcelain` as the cleanliness check.
- Runs `cargo build-man` as the regeneration command.

## Control Flow
- Verifies the relevant documentation/manpage paths are clean before generation starts.
- Runs `cargo build-man`.
- Checks those paths again.
- If generated output changed, prints the changed paths and instructs the developer to rebuild and commit the resulting files.

## Dependencies
- Depends on `git` and the `cargo build-man` subcommand being available.
- Depends on the repo already being in a clean state for the monitored paths.

## Integration Points
- Invoked by the `docs` job in the main CI workflow before deeper documentation validation.
- Couples source documentation, mdman output, and checked-in manpage artifacts.

## Risks
- It is intentionally strict: unrelated local edits in the monitored paths will block validation.
- Assumes `cargo build-man` is deterministic; nondeterministic generation would cause persistent CI churn.

## Test/Build Signals
- Pass means documentation-derived manpage artifacts are consistent with source.
- Failure prints the diff summary and the repair command developers should run.
