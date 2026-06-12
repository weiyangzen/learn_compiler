# Research: sources/cargo/tests/testsuite/corrupt_git.rs

**Purpose**

This file tests Cargo's resilience to corrupted cached git dependencies. It intentionally deletes or truncates files inside `.cargo/git/db` and `.cargo/git/checkouts/.../.git`, then reruns Cargo to ensure source recovery paths can tolerate damaged cache state.

**Important APIs/Data Structures**

- `git::new` creates a synthetic git dependency repository.
- `find_files` recursively collects all files below a target directory into a `Vec<PathBuf>`.
- `make_writable` removes readonly permissions before truncation.
- `cargo_util::paths::remove_file` is used instead of raw `fs::remove_file`.

**Control Flow**

There are two top-level scenarios: corruption in the git database cache and corruption in checkout metadata. Each test first builds a small project with a git dependency so Cargo populates the cache, then recursively enumerates cached files. For every file that still exists, the test deletes it and reruns `cargo check -v` with `CARGO_LOG=cargo::sources::git=trace`; if the file still exists after that recovery attempt, the test truncates it to length 2 and reruns the command again.

**Dependencies**

- Test harness prelude.
- Cargo test support project, manifest, path, and git helpers.
- `cargo_util::paths` for filesystem operations.
- Standard library `fs` and `Path` types.

**Integration Points**

- Hits Cargo's git source cache management in both database and checkout layers.
- Uses real Cargo builds to force refetch/repair behavior instead of mocking source access.
- Enables targeted tracing through `CARGO_LOG` to surface git-source internals during failure investigation.

**Risks**

- This suite assumes Cargo can recover from a wide range of partial corruption; if recovery becomes stricter, the tests may need to distinguish fatal corruption from repairable corruption.
- The recursive delete/truncate strategy is intentionally aggressive and can expose nondeterministic behavior if cache layouts change.
- Permissions handling is platform-sensitive because cached git files may be readonly.

**Test/Build Signals**

- There are no narrow stderr snapshots; success is simply that each follow-up `cargo check -v` completes after corruption.
- The tests also assert the cache directories are non-empty before corruption begins, ensuring the recovery path is actually exercised.
