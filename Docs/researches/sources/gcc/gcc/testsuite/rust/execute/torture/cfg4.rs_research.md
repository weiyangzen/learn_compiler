# Research: sources/gcc/gcc/testsuite/rust/execute/torture/cfg4.rs

## Purpose
This execute torture test uses a deliberately small Rust source file to exercise trait, impl, and associated item checking. It keeps the scenario narrow so gccrs and the DejaGnu harness can attribute success, failure, or emitted diagnostics to one frontend or runtime behavior.

## Important APIs/data structures
- Declared Rust types or traits: Foo.
- Callable items or macros defined here: printf, test, test2, main.
- Crate or item attributes present in the file: feature, no_core, cfg.
- Feature gates enabled in this testcase: no_core.
- Foreign-interface surface touched by the file: extern ABIs C.
- `impl` blocks target these types or traits: Foo.
- Local bindings carrying the observable state in the test body: a, b, c.

## Control flow
- The compiler first parses crate attributes, item declarations, and any inline DejaGnu expectations before running the relevant frontend checks.
- For execute tests, runtime control reaches observable results through FFI printing.

## Dependencies
- Rust feature gates enabled here: no_core.
- Rust attributes shaping the compilation environment: feature, no_core, cfg.
- DejaGnu directives embedded in comments drive the harness contract: // { dg-additional-options "-w -frust-cfg=A" }, // { dg-output "test1\r*\ntest2\r*\n" }.
- The executable path depends on a C ABI `printf` declaration rather than on the Rust standard library.

## Integration points
- The file integrates into the GCC Rust testsuite as a `execute torture test`, so its pass/fail result feeds DejaGnu rather than Cargo.
- Execute cases integrate frontend correctness with runtime behavior by compiling a tiny program and comparing stdout or process status against `dg-output` expectations.
- Entry points or helper items exposed to the harness include printf, test, test2, main.

## Risks
- Small tests like this are brittle to diagnostic wording and span changes, so frontend improvements can require synchronized testcase updates even when semantics stay correct.
- Feature-gated or `no_core` scaffolding can age poorly if gccrs changes bootstrap assumptions or stabilizes previously gated behavior.
- Runtime-oriented tests can hide platform sensitivity in ABI details, stdout formatting, or inline assembly constraints.

## Test/build signals
- Harness mode is effectively `execute` even when the file omits an explicit `dg-do` line.
- Compiler option signals: dg-additional-options: -w -frust-cfg=A.
- Runtime output expectations: dg-output: test1\r*\ntest2\r*\n.
