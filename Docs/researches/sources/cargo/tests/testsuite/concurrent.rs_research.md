# Research: sources/cargo/tests/testsuite/concurrent.rs

**Purpose**

This file stresses Cargo under concurrent process execution. It verifies that multiple installs and builds can run in parallel, file locks are taken and released correctly, locked git revisions remain isolated, debug and release builds can coexist, and verbose diagnostics surface lock contention when expected.

**Important APIs/Data Structures**

- Raw process orchestration uses `build_command()`, `Stdio::piped()`, `spawn()`, threads, and `wait_with_output()`.
- `execs().run_output(...)` validates captured command results after concurrent completion.
- `pkg()` publishes simple registry packages used by install tests.
- `git::new`, `git::tag`, `git::commit`, and `git2::Repository` create revision-sensitive git dependency scenarios.
- `TcpListener`, `channel`, `retry`, `sleep_ms`, and `slow_cpu_multiplier` coordinate blocking and deadlock-sensitive tests.

**Control Flow**

The file starts with parallel installs and parallel registry fetches, then moves into git dependency consistency tests where two builds should resolve different tags or different locked revisions from the same repository. Mid-file tests check same-project parallel builds and lock release after killing one cargo process. The tail covers profile separation, deadlock avoidance with multiple concurrent git-dependent builds, and a verbose lock-contention case where one process intentionally blocks the build directory and another must report `[BLOCKING] waiting for file lock ...`.

**Dependencies**

- Test harness prelude and `crate::utils::cargo_process`.
- Cargo test support for registry publishing, git fixtures, install assertions, path helpers, retries, and output assertions.
- Standard library concurrency and process modules.
- `git2` for tag and commit manipulation.

**Integration Points**

- Exercises Cargo's build-directory lock and install lock behavior.
- Validates registry fetch sharing, git checkout/database coordination, and lockfile-based revision pinning.
- Crosses into build-script execution because several locking scenarios depend on a long-running `build.rs`.

**Risks**

- These tests are timing-sensitive by nature; infrastructure slowdowns can expose latent flakes.
- Locking regressions may appear as hangs instead of clean failures, which is why the suite uses explicit timeouts and side channels.
- The "one install should be bad" case does not assert which process fails, only that one install wins and the executable exists, so subtle user-facing messaging changes may go unnoticed.

**Test/Build Signals**

- Success signals include both processes exiting cleanly and installed executables appearing in Cargo home.
- Negative signals include absence of the lock-wait string in some tests and presence of `[BLOCKING] waiting for file lock on build directory ...` in the verbose contention test.
- Deadlock protection is explicit: `recv_timeout(...).expect("Deadlock!")` turns stalled builds into deterministic failures.
