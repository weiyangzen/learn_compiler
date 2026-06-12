# Research: sources/cargo/tests/testsuite/build_script.rs

## Purpose
This is Cargo's broad regression suite for `build.rs` behavior. It validates how build scripts are compiled, executed, re-run, allowed to emit directives, wired into dependency resolution, and propagated into rustc/rustdoc/test/doc/package flows. The file acts as a specification-by-example for build script semantics and many historical regressions.

## Important APIs/Data Structures
- `#[cargo_test]` marks each scenario as a harness-managed integration test.
- `project()`, `project_in()`, `Package::new(...).publish()`, and `git::new(...)` synthesize path, registry, workspace, and git-backed fixtures.
- `p.cargo(..)` plus fluent assertions (`with_stderr_data`, `with_stdout_data`, `with_status`, `without_status`, `masquerade_as_nightly_cargo`, `env`, `arg`, `args`, `cwd`) define expected Cargo behavior.
- Harness utilities such as `cargo_exe`, `cross_compile`, `rustc_host`, `tools::echo_wrapper`, `sleep_ms`, `slow_cpu_multiplier`, `symlink_supported`, `assert_e2e`, and `remove_dir_all` support cross-target, timing, wrapper, and filesystem-sensitive tests.
- The effective data model is Cargo's build-script output protocol: `cargo:` and `cargo::` lines for `rustc-flags`, `rustc-link-*`, `rustc-env`, `rustc-cfg`, `rustc-check-cfg`, `metadata`, `warning`, `error`, and `rerun-if-*`.

## Control Flow
The file is organized as many short scenario tests, but the main control-flow themes are stable:
1. Create a project graph with specific manifest features, dependency shapes, and `build.rs` output.
2. Run Cargo in a mode that exercises one behavior.
3. Assert exact stderr/stdout and sometimes inspect generated files or rerun behavior after filesystem mutations.

Major coverage buckets:
- Failure handling: build script exit failures, panic output, closed stdin, non-UTF8 output, and backtrace guidance.
- Environment plumbing: `TARGET`, `HOST`, `OUT_DIR`, feature env vars, encoded rustflags, wrappers, linkers, host/target config flags, runners, `RUSTC`, `RUSTDOC`, and profile-derived env values.
- Output parsing and validity: old `cargo:` syntax, new `cargo::` syntax, MSRV gating for new syntax, invalid keys, malformed metadata, and wrong flag classes.
- Dependency propagation: `links`, duplicate-link detection, metadata env propagation, overrides from `[target.<triple>.<links>]`, build-dependencies vs normal dependencies, optional deps, renamed deps, direct-only metadata, and patch interactions.
- Compilation effects: generated code in `OUT_DIR`, propagated `-L`/`-l`/cfg/env flags into libs/tests/doctests/docs, deterministic argument ordering, linker search path preference, and cdylib/runtime-path cases.
- Freshness and invalidation: `rerun-if-changed`, directory watching, target rustflag changes, override changes, interrupted rebuilds, feature toggles, and preservation of `OUT_DIR`.

## Dependencies
- Heavy use of `cargo_test_support` modules for project creation, registry publishing, path resolution, and output matching.
- Uses cross-compilation helpers and nightly masquerading for host-config and unstable build-script metadata cases.
- Standard library imports `env`, `fs`, `io`, and `thread` support direct file mutation, rename/retry loops, and low-level fixture setup.

## Integration Points
- Integrates with Cargo's manifest parser, resolver, fingerprinting, rustc/rustdoc invocation builder, linker flag propagation, host/target configuration, package metadata environment generation, and artifact freshness logic.
- Touches user-visible command families including `build`, `check`, `test`, `doc`, `run`, `bench`, and doctests.
- Connects path dependencies, registry dependencies, workspaces, proc-macros, cdylibs, and native-link metadata into a single behavior surface.
- Several tests target specific upstream issues noted in comments, so the file doubles as a regression ledger for previously broken interactions.

## Risks
- This file is extremely broad; small Cargo changes in output formatting, invalidation logic, or directive ordering can cascade into many failures.
- Some tests depend on mtimes, rename timing, or platform linker/runner behavior and are therefore relatively brittle.
- Nightly-only behavior (`target-applies-to-host`, `host-config`, `any-build-script-metadata`) creates drift risk if unstable contracts move.
- Truncated command matching hides some detail; a false sense of coverage is possible if a command still matches substrings while semantics changed elsewhere.
- The interrupted-build test explicitly notes a current broken edge case, so the suite also documents known debt.

## Test/Build Signals
- Strong build-graph signal: validates actual rustc/rustdoc command lines, not just success/failure.
- Freshness signal: multiple tests mutate files, env vars, config, and features across repeated runs to ensure correct dirty/fresh transitions.
- Error-path signal: expects precise diagnostics for invalid directives, duplicate `links`, missing build scripts, MSRV syntax violations, and logged errors.
- Integration signal: code generation, doctests, cdylibs, metadata env propagation, and host/target configuration demonstrate end-to-end build-script participation across Cargo subsystems.
