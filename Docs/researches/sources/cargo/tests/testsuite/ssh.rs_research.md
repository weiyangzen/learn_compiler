# Research: sources/cargo/tests/testsuite/ssh.rs

## Purpose
This file is the SSH transport testsuite for Cargo git dependencies. It validates host key discovery, known_hosts matching rules, authentication setup, config-based keys, and behavior differences between libgit2/gitoxide paths and public-network cases.

## Important APIs/Data Structures
- `ssh_repo_url`: formats container-backed SSH git URLs.
- `Agent`: launches `ssh-agent`, generates keys, loads them, and exposes `authorized_keys()` for test containers.
- `foo_bar_project(url)`: reusable dependency fixture targeting a git repo over SSH.
- `Container` / `ContainerHandle` for ephemeral `sshd` infrastructure.

## Control Flow
Tests either launch a local SSH container or target GitHub directly. Local tests step through unknown-host failure, extracting the displayed key/fingerprint, writing `known_hosts`, retrying with agent auth, hostname matching variants, invalid-key replacement, and config-based `net.ssh.known-hosts`. Public-network tests assert that a bogus GitHub key overrides bundled keys and that bundled GitHub keys at default or explicit port still progress past host verification to the expected auth failure.

## Dependencies
- `cargo_test_support::containers`, `cargo_test_support::git::cargo_uses_gitoxide`, and project/process/path helpers.
- External system tools `ssh-keygen`, `ssh-agent`, and `ssh-add`.
- Network/container test gating through `#[cargo_test(container_test)]` and `#[cargo_test(public_network_test)]`.

## Integration Points
- Exercises Cargo’s git transport stack, SSH host-key verification, and config sourcing from both OpenSSH files and Cargo config.
- Covers behavior divergence between transport backends by branching on `cargo_uses_gitoxide()`.
- Ties into dependency fetching for git-based Cargo manifests.

## Risks
- Environment-sensitive: depends on container support, SSH tooling, network access, and platform differences.
- Security-sensitive diagnostics around host key changes and auth forwarding must remain precise.
- Public network tests can be flaky, especially on Windows, as noted inline.

## Test/Build Signals
- Many tests assert exact multi-paragraph stderr explaining host-key failures, fingerprints, and remediation steps.
- Success cases typically show `[UPDATING] git repository ...` followed by lockfile resolution.
- Backend-specific auth failures are accepted for GitHub when host verification succeeds but credentials do not.
