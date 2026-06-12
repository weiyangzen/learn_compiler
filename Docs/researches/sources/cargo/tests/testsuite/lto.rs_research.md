# Research: sources/cargo/tests/testsuite/lto.rs

## Purpose
This file tests how Cargo maps profile `lto` settings onto different crate roles and crate types. It covers normal dependencies, shared build/runtime dependencies, proc-macro and build dependencies, `lto = "off"`, incremental rebuild transitions, test/doctest behavior, dylib/cdylib/rlib combinations, and cache stability when commands swap between build and test.

## Important APIs and Data Structures
The file imports `cargo::core::compiler::Lto` and uses two important helpers: `project_with_dep(crate_types)` to build a workspace that exercises multiple crate-type combinations, and `verify_lto(output, krate, krate_info, expected_lto)` to parse verbose rustc command lines from `RawOutput` and classify them as `Run`, `OnlyBitcode`, `OnlyObject`, `ObjectAndBitcode`, or `Off`. Fixtures also rely on `Package::new(...).publish()`, `project()`, and `basic_manifest`.

## Control Flow
The file starts with simple release-profile assertions, then escalates into mixed graphs where a shared dependency may need object code, bitcode, or both depending on its consumers. Mid-file tests check crate-type-specific outcomes with `project_with_dep`, including how rebuilding a subpackage can force different LTO modes on shared dependencies. Additional cases verify `profile.test` and doctest handling, and the final `fresh_swapping_commands` test proves Cargo's cache should not thrash when the same dependency is consumed with different LTO needs across commands.

## Dependencies
This file depends on the testsuite prelude, Cargo's `Lto` enum, registry helpers, and verbose rustc output emitted by the build pipeline. One test is ignored on `windows-gnu`, acknowledging a platform-specific upstream rustc issue.

## Integration Points
These tests operate at the boundary between Cargo's unit graph/profile planner and rustc invocation synthesis. They also touch build scripts, proc macros, doctests, subpackage builds via `--manifest-path`, and profile-specific overrides such as `profile.release.build-override`.

## Risks
LTO planning is cross-cutting and easy to regress when changing compilation-unit reuse or crate-type handling. This suite is sensitive to rustc command-line formatting and to subtle cache invalidation rules, but those sensitivities are valuable because they reflect real optimizer-mode correctness and rebuild-performance guarantees.

## Test/Build Signals
Signals are verbose `[RUNNING] rustc ...` lines containing `-C lto`, `-C linker-plugin-lto`, or `-C embed-bitcode=no`, plus `verify_lto` assertions derived from those lines. Freshness transitions such as `[FRESH]` and `[DIRTY]` are also important because they prove Cargo rebuilds only when the effective LTO mode actually changes.
