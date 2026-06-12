# Research: sources/cargo/tests/testsuite/jobserver.rs

## Purpose
This file verifies Cargo's interaction with the GNU make jobserver protocol. It checks that Cargo exposes jobserver tokens to build scripts and selected subprocesses, does not incorrectly expose them for plain `-j` usage, consumes tokens during parallel builds, and warns when inherited jobserver descriptors are invalid or redundant.

## Important APIs/Data Structures
- `EXE_CONTENT`: embedded Rust program used as both `build.rs` and `src/main.rs`; it reads `CARGO_MAKEFLAGS`, extracts the `--jobserver...` argument, and validates either file descriptors or FIFO paths on Unix.
- `make_exe()`: chooses the platform-appropriate make binary (`make`, `gmake`, or `mingw32-make`).
- `cargo_exe()`: supplies the Cargo binary path for `make`-driven subprocesses.
- `project`, `basic_bin_manifest`, `assert_has_installed_exe`, `paths`, `rustc_host`: harness utilities for constructing runners and subprocess fixtures.
- `TcpListener` plus a coordination thread in `makes_jobserver_used`: used to prove only two dependency build scripts can proceed at once under a two-token jobserver.

## Control Flow
- `jobserver_exists` uses `EXE_CONTENT` as a build script and runs `cargo check -j2`; the script blocks until it consumes and returns a token, proving that build scripts inherit jobserver access.
- `external_subcommand_inherits_jobserver` installs a Cargo subcommand binary and invokes it via `make`, checking that jobserver state is passed through the `cargo <subcommand>` path.
- `runner_inherits_jobserver` builds a custom target runner, then contrasts two cases: inherited jobserver state from the environment via `make -j2`, and non-inheritance for plain Cargo `-j2` flags on `run` and `test`.
- `makes_jobserver_used` creates three path dependencies with blocking build scripts and uses a socket listener to confirm scheduling only admits two concurrent builds before the third proceeds.
- `jobserver_and_j` asserts the warning emitted when Cargo is given both an external jobserver and its own `-j` flag.
- `jobserver_invalid_fd_warning` injects impossible jobserver file descriptors through `MAKEFLAGS` and verifies Cargo degrades to a warning instead of aborting the build.

## Dependencies
- Standard library: `env`, `TcpListener`, `Command`, `thread`.
- Cargo test harness: `crate::prelude::*`, `cargo_exe`, `project`, `paths`, `str`, `rustc_host`.
- `cargo_util::is_ci` is used to relax tool-availability assumptions in CI for `make`-based tests.

## Integration Points
- Integrates with Cargo's build-script environment setup, external subcommand execution path, target-runner support, test execution, and warning emission around concurrency configuration.
- Depends on the host's `make` implementation where available; the tests explicitly skip if `make --version` is unavailable outside CI.
- Touches both Cargo-generated environment variables (`CARGO_MAKEFLAGS`) and Make-provided ones (`MAKEFLAGS`).

## Risks
- These tests are environment-sensitive. Availability and behavior of `make`, FIFO-based jobservers, and platform file-descriptor semantics can vary.
- The file intentionally distinguishes "jobserver inherited from environment" from "parallelism requested with `-j`". That distinction is subtle and easy to break in refactors around subprocess spawning.
- The socket-based concurrency proof is timing-sensitive by design, though it avoids sleeps by coordinating with blocking accepts and repeated nonblocking checks.
- Windows validation is shallow for descriptor semantics because the embedded validator does not attempt the Unix-style FD/FIFO checks there.

## Test/Build Signals
- Success is mostly behavioral: builds complete only when jobserver propagation is correct, and socket gating in `makes_jobserver_used` observes the expected two-at-a-time limit.
- Failure cases explicitly check for `no jobserver from env` when only `-j2` is used.
- Warning coverage includes the redundant-`-j` case and invalid inherited descriptors.
