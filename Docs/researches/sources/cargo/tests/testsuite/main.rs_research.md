# Research: sources/cargo/tests/testsuite/main.rs

## Purpose
This file is the root module for Cargo's testsuite binary. Its primary role is to register every testsuite module, define a shared prelude re-export, and host a couple of harness-level smoke tests that must live at the root.

## Important APIs and Data Structures
The dominant structure is the long list of `mod ...;` declarations, including all modules in this work item (`lints_table`, `list_availables`, `local_registry`, and others). `pub mod prelude` re-exports `crate::utils::ext::{CargoCommandExt, CargoProjectExt}` and `cargo_test_support::prelude::*`, providing the common extension traits used throughout the tests. The file also contains a static vector of `(path, name, expected)` tuples in `check_test_dir`.

## Control Flow
There is almost no runtime logic beyond module inclusion. `aaa_trigger_cross_compile_disabled_check()` intentionally runs early to initialize cross-compilation-disable state, and `check_test_dir()` validates the path-normalization logic that maps test source paths and function names to per-test output directories.

## Dependencies
This file depends on the local `utils` module, the Cargo test support prelude, and every sibling testsuite module it declares. It also uses `cargo_test_support::paths::test_dir` in the root-level harness check.

## Integration Points
As the crate root, this file is the integration point that makes every testsuite module part of the compiled test binary. The prelude export is especially important because all child test files import `crate::prelude::*` rather than referencing support traits directly.

## Risks
Breakage here can disable large parts of the testsuite at compile time by omitting modules or changing the shared prelude surface. The `check_test_dir` assertions also lock in the naming convention for artifact directories, so harness refactors need to account for that contract.

## Test/Build Signals
The main signal is successful compilation of all declared modules into one test crate. The two local tests additionally signal that cross-compile gating initializes early and that `paths::test_dir` produces stable, expected directory names from source/test identifiers.
