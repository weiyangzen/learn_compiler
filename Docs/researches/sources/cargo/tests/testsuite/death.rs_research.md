# Research: sources/cargo/tests/testsuite/death.rs

## Purpose
This file is a targeted regression test for interrupt handling. It verifies that interrupting Cargo while a build script is blocked also terminates the build-script subprocess tree, rather than leaving children or locked artifacts behind.

## Important APIs/Data Structures
- `project()` with a `build.rs` that opens a `TcpStream` and blocks on `read()`: creates a deterministic long-running child process.
- `TcpListener`: acts as the synchronization point between the test harness and the build script.
- `ctrl_c(child: &mut Child)`: platform-specific helper that sends `SIGINT` to the process group on Unix or force-kills the process on Windows.
- `slow_cpu_multiplier(...)`: gives Windows teardown extra time before deleting build artifacts.
- `std::process::{Child, Stdio}`: used to spawn Cargo manually instead of through the higher-level `.run()` helper.

## Control Flow
The test binds a local TCP listener, builds a package whose build script connects back and then blocks forever, spawns `cargo check` with a dedicated process-group setup env var, accepts the build-script connection, and interrupts Cargo. It then confirms Cargo exits unsuccessfully, verifies the socket has been closed or reset, and finally retries deleting the `target` directory to ensure no lingering subprocess still holds file handles.

## Dependencies
- `crate::prelude::*` for project setup.
- `cargo_test_support::{project, slow_cpu_multiplier}` for fixture creation and timing backoff.
- Standard library networking, I/O, process, filesystem, and threading APIs.
- `libc::kill` on Unix for process-group interrupt delivery.

## Integration Points
The test reaches below ordinary Cargo command assertions into process-management behavior: process-group setup, child teardown, build-script lifetime management, and Windows job-object semantics. It is specifically validating Cargo's responsibility for cleaning up descendants when the top-level process is interrupted.

## Risks
This is timing-sensitive and platform-sensitive. Windows may delay full process teardown, which is why the test loops when deleting the build directory. Any change in how Cargo groups child processes, or in how the harness sets `__CARGO_TEST_SETSID_PLEASE_DONT_USE_ELSEWHERE`, can break the assumption that a single interrupt should terminate the entire subprocess tree.

## Test/Build Signals
The strongest signals are an unsuccessful Cargo exit after interruption, a socket read that returns EOF or `ConnectionReset`, and successful removal of the `target` directory after a bounded retry loop. Failure to delete `target` is treated as evidence that a build-script process still exists.
