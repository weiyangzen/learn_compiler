# Research: sources/gcc/gcc/testsuite/rust/execute/torture/issue-2906.rs

## Purpose
This file is a `Rust execute testcase` under `gcc/testsuite/rust/execute/torture` that locks down regression coverage for compiler issue 2906. It declares crate-level attributes such as feature(no_core), no_core to keep the testcase self-contained. The test avoids the standard library and often rebuilds only the language items or traits it needs, which makes frontend and lowering behavior easier to isolate. The executable surface is centered on is_origin, main.

## Important APIs/data structures
- Enabled unstable features: no_core.
- Function definitions present in the file: is_origin, main.
- Struct types shaping state or fixtures: Point.

## Control flow
- The testcase is driven through `main`, which computes a small result or triggers an observable side effect so the execute harness can distinguish success from failure.
- Source-level branching and execution structure includes 3 `if` site(s), 1 `match` site(s), 1 `return` site(s).
- Pattern selection is validated by arranging mutually exclusive arms where only the correct lowered branch yields the expected return value or output.

## Dependencies
- Frontend dependencies include unstable features no_core, which means the testcase is tied to compiler support for those gated capabilities.
- DejaGNU directives embedded in comments further constrain the environment: // { dg-warning "field is never read: .x." "" { target *-*-* } .-1 }, // { dg-warning "field is never read: .y." "" { target *-*-* } .-2 }.

## Integration points
- The file integrates with GCC's Rust execute tests through in-source `dg-*` comments, a `main` entrypoint or helper module, and the testsuite runtime that treats exit code zero as success unless stated otherwise.
- Embedded harness directives define integration behavior such as runtime output checks or extra compiler flags: // { dg-warning "field is never read: .x." "" { target *-*-* } .-1 }, // { dg-warning "field is never read: .y." "" { target *-*-* } .-2 }.

## Risks
- A regression here would usually mean the Rust frontend or lowering pipeline no longer preserves the regression coverage for compiler issue 2906 contract that this file isolates.
- Because these tests rebuild only tiny slices of core language support, they can drift from real library definitions; that is useful for isolation but can hide ecosystem-level integration issues.

## Test/build signals
- The harness ultimately interprets the `main` return value as the process exit code, so the final expression encodes success or failure.
