# Research: sources/cargo/tests/testsuite/check_cfg.rs

    ## Purpose
    - Dedicated suite for Cargo’s propagation of rustc `--check-cfg` arguments and related fingerprinting/config behavior.
- The tests cover feature-derived cfg values, optional and namespaced dependency features, built-in cfg names for doc/test, build-script feedback, workspace/local config tables, invalid config shapes, and fingerprint invalidation when declared cfg inputs change.

    ## Important APIs/Data Structures
    - The local `x!` macro abstracts platform-specific quoting so assertions can match rustc command lines on Windows and non-Windows hosts.
- `project()` and `basic_manifest(...)` build fixtures with features, optional dependencies, build scripts, and workspace config sections, while `str!` stores longer expected stderr blocks.
- Assertions center on `.with_stderr_contains(...)`, `.with_stderr_does_not_contain(...)`, `.with_stderr_data(...)`, and repeated `cargo check -v`/`cargo doc -v`/`cargo test -v` runs to observe rustc invocations and fingerprints.

    ## Control Flow
    - The early tests prove Cargo forwards declared feature names into `--check-cfg` and that reordering those declarations does not dirty fingerprints unless the set actually changes.
- Middle scenarios extend that contract to `cargo test`, doctests, build-script-emitted check-cfg directives, and overrides where Cargo must merge or replace information correctly.
- The final block validates `[lints.rust.unexpected_cfgs]`-style config placement and inheritance rules at package and workspace scope, including malformed configurations and fingerprint changes caused by config edits.

    ## Dependencies
    - Imports `crate::prelude::*` and `cargo_test_support::{basic_manifest, project, str}`.
- Operationally depends on Cargo’s rustc command-line construction, build-script protocol, and fingerprint invalidation logic.

    ## Integration Points
    - This file is the main integration point between Cargo feature/config metadata and rustc’s `unexpected_cfgs` lint interface.
- It also exercises how `check`, `test`, `doc`, build scripts, and workspace config all converge on a single set of `--check-cfg` arguments.

    ## Risks
    - Because the assertions inspect verbose rustc command lines, even quoting or argument-order changes can cause churn.
- The build-script and config tests are semantically dense, so subtle regressions in merge precedence or inheritance can be hard to localize from a failing snapshot alone.

    ## Test/Build Signals
    - Passing signals include specific `--check-cfg` fragments in verbose stderr, preserved fingerprints across no-op changes, and explicit dirty rebuild reasons when the declared cfg set changes.
- Invalid configuration scenarios assert precise manifest/config diagnostics, while warning-oriented tests look for `unexpected_cfgs` messages when Cargo intentionally stops declaring a value.
