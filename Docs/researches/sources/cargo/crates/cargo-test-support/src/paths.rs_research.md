# Research: sources/cargo/crates/cargo-test-support/src/paths.rs

## Purpose
Centralizes per-test sandbox path management and reusable filesystem/path utilities for Cargo’s integration tests.

## Important APIs/Data Structures
- Global/root helpers: `set_global_root`, `global_root`, `root`, `home`, `cargo_home`, `log_dir`, `log_file`.
- `TestIdGuard`: RAII token that resets thread-local test identifiers on drop.
- Thread locals `TEST_ID` and `TEST_DIR` track the current test sandbox.
- `CargoPathExt` trait adds URL conversion, recursive removal, mkdir, recursive listing, time travel, and directory layout assertions to `Path`/`PathBuf`.
- Platform helpers: `get_lib_filename`, `get_lib_prefix`, `get_lib_extension`, `sysroot`, `windows_reserved_names_are_allowed`, `test_dir`.

## Control Flow
- `init_root` assigns a unique numeric ID, chooses the test directory name, stores it in thread locals, initializes the global root once, clears any previous sandbox, recreates it, and on non-Windows creates a `t0` symlink alias for the first test.
- `root` and related helpers derive subdirectories lazily from the thread-local test path.
- `log_file` enumerates `.jsonl` log files, sorts them chronologically by file name, and asserts the expected count before returning the indexed entry.
- `CargoPathExt::move_in_time` recursively rewrites mtimes while skipping the `target/` subtree for directories.
- `assert_dir_layout` walks files, filters ignored path patterns with compare redactions, and snapshots the resulting layout.
- `do_op` retries a filesystem operation after clearing read-only permissions if permission errors occur.
- `test_dir` converts source file locations and test names into stable relative sandbox names.

## Dependencies
- `crate::compare::{assert_e2e, match_contains}`
- `filetime`
- `itertools`
- `walkdir`
- `std::{cell, fs, io, path, process, sync, atomic}`
- `windows-sys` on Windows

## Integration Points
- The proc macro in `cargo-test-macro` injects calls to `test_dir` and `init_root`.
- Directory layout assertions depend on the redaction rules from [src/compare.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/compare.rs).
- Many helpers in [src/lib.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-test-support/src/lib.rs) rely on these sandbox paths.

## Risks
- The module uses global and thread-local state; tests that bypass `#[cargo_test]` will panic when requesting `root()`.
- Windows path handling intentionally shortens directories to avoid path-length issues, which can obscure full test names.
- Filesystem timestamp manipulation and permission clearing are inherently platform-sensitive.

## Test/Build Signals
- This module is executed for nearly every `#[cargo_test]` test, so sandbox setup failures are immediately visible.
- Snapshot-based directory layout assertions provide strong regression signals for Cargo artifact placement.
