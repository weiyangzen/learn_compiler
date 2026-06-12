# Research: sources/cargo/tests/testsuite/cfg.rs

    ## Purpose
    - Broad regression coverage for Cargo’s parsing and evaluation of manifest `cfg(...)` target expressions.
- The tests span happy paths, registry propagation, invalid cfg syntax, multiple-match handling, target discovery via rustflags, custom cfg-discovery failures, raw identifiers, keyword handling, and boolean/combinator expressions.

    ## Important APIs/Data Structures
    - `project()` and `basic_manifest(...)` construct manifests with `[target.'cfg(...)'.dependencies]` sections and related fixtures.
- `cargo_test_support::registry::Package` supplies registry packages, including `.target_dep(...)` cases that simulate cfg-specific dependencies published to the registry.
- `rustc_host()` and custom environment setup are used in the cfg-discovery scenarios where Cargo must reason about the compiler-reported target configuration.

    ## Control Flow
    - The file starts with direct manifest-level cfg selection tests (`cfg_easy`, `dont_include`, `works_through_the_registry`, `ignore_version_from_other_platform`).
- It then validates parser errors (`bad_target_spec`, `bad_target_spec2`) and matching semantics such as duplicate matches, `any(...)`, and exclusive dependency kinds.
- The back half covers more subtle parsing and discovery behavior: raw identifiers, cfg keywords/booleans, `not`/combinators, and cases where rustflags should or should not affect Cargo’s cfg evaluation.

    ## Dependencies
    - Imports `crate::prelude::*`, registry helpers, `rustc_host`, and manifest/project builders.
- Depends on both Cargo’s manifest parser and Cargo’s interaction with rustc for cfg discovery.

    ## Integration Points
    - This file is the integration point between manifest target sections and the resolver’s platform filtering logic.
- It also validates that cfg-conditioned dependencies behave consistently across path dependencies, registry dependencies, and compiler-discovered target properties.

    ## Risks
    - Many assertions are platform-sensitive because they branch on Unix vs Windows or on host-target properties.
- The cfg-discovery tests are especially fragile because they depend on compiler-facing behavior and environment variables in addition to Cargo’s own parser.

    ## Test/Build Signals
    - Positive cases show normal locking, downloading, checking, and finishing output for only the applicable dependencies.
- Negative cases assert exact manifest parse errors or cfg-discovery diagnostics, making the wording of those messages part of the contract.
