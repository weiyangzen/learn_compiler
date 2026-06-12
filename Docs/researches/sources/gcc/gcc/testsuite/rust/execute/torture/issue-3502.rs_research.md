# Research: sources/gcc/gcc/testsuite/rust/execute/torture/issue-3502.rs

## Purpose
This file is a `Rust execute testcase` under `gcc/testsuite/rust/execute/torture` that locks down regression coverage for compiler issue 3502. It declares crate-level attributes such as feature(no_core), no_core, feature(lang_items) to keep the testcase self-contained. The test avoids the standard library and often rebuilds only the language items or traits it needs, which makes frontend and lowering behavior easier to isolate. The executable surface is centered on printf, parent, child, main.

## Important APIs/data structures
- Enabled unstable features: no_core, lang_items.
- Language items provided locally: sized.
- Function definitions present in the file: printf, parent, child, main.
- External ABI entry points referenced directly: printf [C].
- Traits declared here: Sized, Parent, Child.
- Struct types shaping state or fixtures: Foo.
- `impl` surfaces exercised directly: Parent<u32> for Foo, Child for Foo.

## Control flow
- The testcase is driven through `main`, which computes a small result or triggers an observable side effect so the execute harness can distinguish success from failure.
- Source-level branching and execution structure includes 2 `for` site(s), 1 `return` site(s), 2 `unsafe` site(s).
- Observable output is produced through C-ABI printing calls, which turns code-generation correctness into a concrete runtime transcript.
- Any `for` loop coverage depends on successful desugaring to iterator protocol calls, so the loop body is only the visible tip of a larger trait-based expansion.

## Dependencies
- Frontend dependencies include unstable features no_core, lang_items, which means the testcase is tied to compiler support for those gated capabilities.
- It also depends on a C runtime surface being linkable for the referenced extern functions.
- DejaGNU directives embedded in comments further constrain the environment: /* { dg-output "parent 123\r*\nchild\r*\n" } */, // { dg-warning "field is never read: .my_int." "" { target *-*-* } .-1 }.
- NUL-terminated string literals show that the test is prepared to cross a raw C ABI boundary without `std` helpers.

## Integration points
- The file integrates with GCC's Rust execute tests through in-source `dg-*` comments, a `main` entrypoint or helper module, and the testsuite runtime that treats exit code zero as success unless stated otherwise.
- Embedded harness directives define integration behavior such as runtime output checks or extra compiler flags: /* { dg-output "parent 123\r*\nchild\r*\n" } */, // { dg-warning "field is never read: .my_int." "" { target *-*-* } .-1 }.
- Any extern block integrates the testcase with the platform C ABI, usually for output or for checking symbol naming and variadic-call lowering.

## Risks
- A regression here would usually mean the Rust frontend or lowering pipeline no longer preserves the regression coverage for compiler issue 3502 contract that this file isolates.
- Because these tests rebuild only tiny slices of core language support, they can drift from real library definitions; that is useful for isolation but can hide ecosystem-level integration issues.
- Unsafe pointer casts or C ABI calls make the scenario sensitive to layout, calling convention, and code-generation details that may vary by target.

## Test/build signals
- Runtime stdout is part of the pass condition, with expected transcript fragments such as parent 123\r*\nchild\r*\n.
- The harness ultimately interprets the `main` return value as the process exit code, so the final expression encodes success or failure.
- C-library output calls provide a secondary build/run signal by making the chosen control-flow path externally visible.
