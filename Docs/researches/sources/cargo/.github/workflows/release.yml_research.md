# Research: sources/cargo/.github/workflows/release.yml

## Purpose
This workflow publishes Cargo to crates.io when the Rust release process pushes a version tag matching `0.*`. It isolates the publish action behind a dedicated environment that supplies the registry token.

## Important APIs/Data Structures
- Trigger: `push.tags` restricted to `0.*`.
- Top-level `concurrency.group: release` prevents overlapping publishes.
- Single `crates-io` job with environment `release` for secret scoping.
- Publishing is delegated to `./publish.py`.

## Control Flow
- A matching tag push starts the workflow.
- The source code is checked out on an Ubuntu runner.
- The publish script runs with `CARGO_REGISTRY_TOKEN` injected from GitHub Secrets via the `release` environment.

## Dependencies
- Depends on Rust's release tooling pushing tags in the expected format.
- Depends on a repository-local `publish.py` implementation.
- Depends on GitHub Environments and a valid crates.io API token secret.

## Integration Points
- Connects the Cargo repo to crates.io distribution.
- Acts as the final step after external release orchestration in `rust-lang/promote-release`.

## Risks
- Tag-pattern mistakes could trigger an unintended publish attempt.
- All publish behavior is concentrated in `publish.py`; failures there are opaque from this YAML alone.
- Concurrency protection avoids duplicate publishes but not a bad publish from a bad tag or bad artifact state.

## Test/Build Signals
- Success signal is completion of `./publish.py` under the release environment.
- There is no pre-publish build in this workflow, so it relies on prior CI and release-process guarantees.
