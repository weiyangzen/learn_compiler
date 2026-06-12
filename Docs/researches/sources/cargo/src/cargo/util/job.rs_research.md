# Research: sources/cargo/src/cargo/util/job.rs

## Purpose
This module abstracts process-tree teardown behavior so Ctrl-C or parent death behaves sensibly across platforms, especially on Windows where child processes do not automatically die with Cargo.

## Important APIs/Data Structures
- `pub use self::imp::Setup` exposes a platform-specific setup handle.
- `setup() -> Option<Setup>` delegates to the OS-specific implementation.
- On Windows, `Setup` owns a `Handle` wrapping a Windows Job Object.

## Control Flow
- On Unix, `setup` is mostly a no-op except for a test-only environment variable that triggers `setsid()` so subprocess-kill behavior can be tested.
- On Windows, `setup` creates a Job Object, configures `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`, and assigns the current process to that job.
- Windows errors are intentionally ignored by returning `None`, because older systems or nested-job environments may not support the desired behavior.
- `Drop for Setup` resets the job object's limit information on normal shutdown so ordinary exits do not kill child processes.

## Dependencies
- Unix path uses `libc`.
- Windows path uses `windows_sys` job-object APIs and `tracing::info`.

## Integration Points
- Called near Cargo process startup so the rest of the program inherits correct subprocess lifetime semantics.
- The returned `Setup` value must stay alive for the lifetime of the Cargo invocation.

## Risks
- Windows behavior is explicitly best-effort; failure to create or configure the job silently disables the feature.
- The Unix `setsid` branch is test-oriented and only activated by a special environment variable.

## Test/Build Signals
This file has no local unit tests, but the comments refer to integration tests that rely on the Unix `setsid` escape hatch.
