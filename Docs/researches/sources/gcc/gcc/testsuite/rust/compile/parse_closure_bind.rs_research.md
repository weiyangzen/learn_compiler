# Research: sources/gcc/gcc/testsuite/rust/compile/parse_closure_bind.rs

## Purpose
This compile test uses `parse_closure_bind.rs` to lock down visibility and privacy enforcement. The source comment highlights the intent directly: TODO: this should typecheck.

## Important APIs/data structures
- Declared Rust types or traits: Sized, FnOnce, Output.
- Callable items or macros defined here: call_once, foo.
- Lang items or builtin macro hooks referenced by attribute: sized, fn_once, fn_once_output.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core, lang_items.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.

## Dependencies
- Rust feature gates enabled here: no_core, lang_items.
- Rust attributes shaping the compilation environment: feature, no_core.
- DejaGnu directives embedded in comments drive the harness contract: // { dg-additional-options "-frust-compile-until=typecheck" }.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- Entry points or helper items exposed to the harness include call_once, foo.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Compiler option signals: dg-additional-options: -frust-compile-until=typecheck.
- Success is signaled by the absence of unexpected diagnostics and by the file reaching the intended frontend or runtime phase.
