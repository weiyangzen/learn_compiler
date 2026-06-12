# Research: sources/cargo/crates/cargo-test-support/src/containers.rs

## Purpose
Provides a small Docker-based harness for Cargo tests that need disposable network services or isolated filesystem environments inside containers.

## Important APIs/Data Structures
- `Container`: builder holding a container build context path and pending files to inject.
- `ContainerHandle`: runtime handle with container name and discovered port mappings.
- `MkFile`: builder for files copied into the container tar stream, with path, contents, and mode.

## Control Flow
- `Container::new` asserts `CARGO_CONTAINER_TESTS` is set and resolves the requested context under the crate’s `containers/` directory.
- `file` accumulates `MkFile` definitions.
- `launch` allocates a unique container name, removes leftovers, builds the image under a global mutex, creates the container, copies any injected files via `docker cp -`, starts it, inspects Docker metadata, extracts host port mappings, and waits until each published port accepts TCP connections.
- `ContainerHandle::exec` shells into the running container via `docker container exec`.
- `ContainerHandle::read_file` copies a file out via `docker cp`, reads the tar stream, and returns text contents.
- `Drop for ContainerHandle` removes the container unless `CARGO_CONTAINER_TEST_KEEP` is set.

## Dependencies
- `cargo_util::ProcessBuilder`
- `serde_json`
- `tar`
- `std::process::Command`
- `std::sync::{Mutex, atomic}`
- `std::net::TcpStream`

## Integration Points
- Intended for tests gated by `#[cargo_test(container_test)]` from the macro crate.
- Uses fixture directories under `containers/` such as the Apache and SSHD subtrees.
- Relies on the host Docker CLI and daemon.

## Risks
- The API panics aggressively on Docker failures, inspect schema changes, missing ports, or unexpected connection errors.
- Readiness checks only verify TCP acceptability, not higher-level protocol health.
- Global image build locking avoids concurrent build races but can serialize container-heavy tests.

## Test/Build Signals
- Container tests are opt-in via environment variable, which is an explicit signal that they are expensive and environment-sensitive.
- Successful port probing and cleanup behavior are the runtime signals this helper is designed to provide.
