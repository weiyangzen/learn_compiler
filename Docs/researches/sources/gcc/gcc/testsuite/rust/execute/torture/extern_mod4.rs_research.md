# Research: sources/gcc/gcc/testsuite/rust/execute/torture/extern_mod4.rs

## Purpose
This file is a `Rust execute testcase` under `gcc/testsuite/rust/execute/torture` that locks down cross-file module resolution and extern-call interaction. It declares crate-level attributes such as feature(no_core), no_core to keep the testcase self-contained. The test avoids the standard library and often rebuilds only the language items or traits it needs, which makes frontend and lowering behavior easier to isolate. The executable surface is centered on printf, main. It also relies on local modules like modules.

## Important APIs/data structures
- Enabled unstable features: no_core.
- Function definitions present in the file: printf, main.
- External ABI entry points referenced directly: printf [C].
- Module structure visible in the file: modules.

## Control flow
- The testcase is driven through `main`, which computes a small result or triggers an observable side effect so the execute harness can distinguish success from failure.
- Source-level branching and execution structure includes 1 `return` site(s), 1 `unsafe` site(s).
- Observable output is produced through C-ABI printing calls, which turns code-generation correctness into a concrete runtime transcript.

## Dependencies
- Frontend dependencies include unstable features no_core, which means the testcase is tied to compiler support for those gated capabilities.
- It depends on local module wiring for modules.
- It also depends on a C runtime surface being linkable for the referenced extern functions.
- DejaGNU directives embedded in comments further constrain the environment: // { dg-additional-options "-w" }, // { dg-output "12\r*" }.
- NUL-terminated string literals show that the test is prepared to cross a raw C ABI boundary without `std` helpers.

## Integration points
- The file integrates with GCC's Rust execute tests through in-source `dg-*` comments, a `main` entrypoint or helper module, and the testsuite runtime that treats exit code zero as success unless stated otherwise.
- Embedded harness directives define integration behavior such as runtime output checks or extra compiler flags: // { dg-additional-options "-w" }, // { dg-output "12\r*" }.
- The external module declaration links this translation unit to a sibling filesystem module, so name resolution spans more than one file.
- Any extern block integrates the testcase with the platform C ABI, usually for output or for checking symbol naming and variadic-call lowering.

## Risks
- A regression here would usually mean the Rust frontend or lowering pipeline no longer preserves the cross-file module resolution and extern-call interaction contract that this file isolates.
- Because these tests rebuild only tiny slices of core language support, they can drift from real library definitions; that is useful for isolation but can hide ecosystem-level integration issues.
- Unsafe pointer casts or C ABI calls make the scenario sensitive to layout, calling convention, and code-generation details that may vary by target.

## Test/build signals
- Runtime stdout is part of the pass condition, with expected transcript fragments such as 12\r*.
- The testcase requests extra compiler options -w, which are part of reproducing the intended behavior.
- The harness ultimately interprets the `main` return value as the process exit code, so the final expression encodes success or failure.
- C-library output calls provide a secondary build/run signal by making the chosen control-flow path externally visible.
