# Research: sources/gcc/gcc/testsuite/rust/compile/torture/struct_decl.rs

## Purpose
This compile torture test uses a deliberately small Rust source file to exercise data layout, constructors, and pattern/form checking. It keeps the scenario narrow so gccrs and the DejaGnu harness can attribute success, failure, or emitted diagnostics to one frontend or runtime behavior.

## Important APIs/data structures
- Declared Rust types or traits: Foo.
- Callable items or macros defined here: main.
- Crate or item attributes present in the file: feature, no_core.
- Feature gates enabled in this testcase: no_core.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For compile-oriented files, the main control path ends when parsing, name resolution, type checking, borrow checking, attribute validation, or diagnostic emission reaches the expected state.
- Inline `dg-error` or `dg-warning` annotations make diagnostic position and wording part of the expected control outcome.
- `dg-final` directives add a post-compilation verification stage, usually by scanning generated assembly or debug records.

## Dependencies
- Rust feature gates enabled here: no_core.
- Rust attributes shaping the compilation environment: feature, no_core.
- DejaGnu directives embedded in comments drive the harness contract: // { dg-additional-options "-fdump-tree-gimple -frust-crate=example" }, // { dg-warning "field is never read" "" { target *-*-* } .-1 }, // { dg-warning "unused name" "" { target *-*-* } .-1 }, // { dg-final { scan-tree-dump-times {(?n)const struct example::Foo my_foo;$} 1 gimple } }.

## Integration points
- The file integrates into the GCC Rust testsuite as a `compile torture test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Compile-only cases primarily exercise parser, resolver, type checker, privacy logic, borrow checking, or attribute validation in gccrs.
- Entry points or helper items exposed to the harness include main.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Because expected failures are encoded inline, any change to message text, line mapping, or recovery order can flip the test result.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.

## Test/build signals
- Harness mode is effectively `compile` even when the file omits an explicit `dg-do` line.
- Compiler option signals: dg-additional-options: -fdump-tree-gimple -frust-crate=example.
- Expected warnings: dg-warning: field is never read" "" { target *-*-*, dg-warning: unused name" "" { target *-*-*.
