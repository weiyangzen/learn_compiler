# Research: sources/cargo/tests/testsuite/glob_targets.rs

## Purpose
This file validates target-selection glob patterns such as `--bin 'bi*1'` and `--example 'ex*1'` across many Cargo subcommands. Its purpose is to lock down which commands accept globbed target selectors, which extra targets are compiled as dependencies of those selections, and which commands reject glob patterns outright.

## Important APIs/data structures
The file is organized as a table of small tests over a shared fixture. `full_project()` constructs a package with examples, benches, tests, the main binary, and two `src/bin` binaries. Each test then invokes a Cargo command through `Project::cargo` and asserts stderr snapshots using `cargo_test_support::str`; `.unordered()` is used when rustc invocation order is nondeterministic.

There are no custom structs, but the repeated categories effectively encode a matrix: command family (`build`, `check`, `doc`, `fix`, `test`, `bench`, `install`, `rustdoc`, `rustc`) crossed with target kind (`example`, `bin`, `bench`, `test`).

## Control flow
Each test builds the same fixture and runs exactly one command, except `run_example_and_bin()`, which covers two negative cases. The command output is matched against expected rustc or rustdoc invocations to confirm Cargo resolved the glob to the intended target. For commands like `build --bench` and `test --test`, the snapshots also show extra binaries or the library being compiled because those target kinds depend on more than the named file alone.

The negative path is important: `cargo run` is explicitly expected to reject glob patterns for both `--bin` and `--example`. Everything else in the file asserts acceptance and then checks the profile (`dev`, `test`, `bench`, `release`) and generated artifact paths that result.

## Dependencies
This module depends only on the Cargo testsuite prelude and the `cargo_test_support` `Project`, `project()`, and snapshot helper macros. It does not touch the network, registry, or git; all behavior is local target graph selection and command execution.

## Integration points
The file is a high-level contract for Cargo's CLI parsing and target filtering. It integrates user-supplied glob patterns with target discovery in manifest defaults, command-specific execution semantics, and downstream tool invocation (`rustc`, `rustdoc`). Because it snapshots emitted artifact locations, it also intersects with profile selection and path conventions in Cargo's target directory.

## Risks
This suite is snapshot-heavy and therefore sensitive to changes in command wording, compilation order, or target scheduling. Some expectations intentionally include dependent target compilation, so internal changes to what Cargo considers required for bench/test execution could alter the outputs. Shell quoting of `*` is also implicit in the command strings, so differences in argument handling inside the test harness would be visible here.

## Test/build signals
The signals are precise stderr snapshots showing `[COMPILING]`, `[CHECKING]`, `[DOCUMENTING]`, `[FIXING]`, `[RUNNING]`, `[GENERATED]`, and install banners. Successful coverage means each command selects only the intended glob-matched target while still compiling any necessary support targets, and `cargo run` emits the expected hard error for glob usage.
