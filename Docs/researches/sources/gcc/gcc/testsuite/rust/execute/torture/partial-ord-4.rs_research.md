# Research: sources/gcc/gcc/testsuite/rust/execute/torture/partial-ord-4.rs

## Purpose
This file is a `Rust execute testcase` under `gcc/testsuite/rust/execute/torture` that locks down manual `PartialOrd` semantics and relational operator lowering. It declares crate-level attributes such as feature(no_core), no_core, feature(intrinsics, lang_items) to keep the testcase self-contained. The test avoids the standard library and often rebuilds only the language items or traits it needs, which makes frontend and lowering behavior easier to isolate. The executable surface is centered on eq, ne, partial_cmp, puts, print, main. It also relies on local modules like core, option, marker, cmp.

## Important APIs/data structures
- Enabled unstable features: no_core, intrinsics, lang_items.
- Language items provided locally: None, Some, sized, eq, partial_ord.
- Function definitions present in the file: eq, ne, partial_cmp, puts, print, main.
- External ABI entry points referenced directly: puts [C].
- Traits declared here: Sized, PartialEq, PartialOrd.
- Struct types shaping state or fixtures: Foo.
- Enum types shaping variants or control decisions: Option, Ordering.
- Module structure visible in the file: core, option, marker, cmp.
- `impl` surfaces exercised directly: PartialEq for i32, PartialOrd for i32, PartialEq for Foo, PartialOrd for Foo.

## Control flow
- The testcase is driven through `main`, which computes a small result or triggers an observable side effect so the execute harness can distinguish success from failure.
- Source-level branching and execution structure includes 4 `if` site(s), 4 `for` site(s), 1 `unsafe` site(s).
- Observable output is produced through C-ABI printing calls, which turns code-generation correctness into a concrete runtime transcript.
- Any `for` loop coverage depends on successful desugaring to iterator protocol calls, so the loop body is only the visible tip of a larger trait-based expansion.

## Dependencies
- Frontend dependencies include unstable features no_core, intrinsics, lang_items, which means the testcase is tied to compiler support for those gated capabilities.
- It depends on local module wiring for core, option, marker, cmp.
- It also depends on a C runtime surface being linkable for the referenced extern functions.
- DejaGNU directives embedded in comments further constrain the environment: /* { dg-output "a == b\r*\na != c\r*\n" }*/, /* { dg-options "-w" } */.

## Integration points
- The file integrates with GCC's Rust execute tests through in-source `dg-*` comments, a `main` entrypoint or helper module, and the testsuite runtime that treats exit code zero as success unless stated otherwise.
- Embedded harness directives define integration behavior such as runtime output checks or extra compiler flags: /* { dg-output "a == b\r*\na != c\r*\n" }*/, /* { dg-options "-w" } */.
- Any extern block integrates the testcase with the platform C ABI, usually for output or for checking symbol naming and variadic-call lowering.

## Risks
- A regression here would usually mean the Rust frontend or lowering pipeline no longer preserves the manual `PartialOrd` semantics and relational operator lowering contract that this file isolates.
- Because these tests rebuild only tiny slices of core language support, they can drift from real library definitions; that is useful for isolation but can hide ecosystem-level integration issues.
- Unsafe pointer casts or C ABI calls make the scenario sensitive to layout, calling convention, and code-generation details that may vary by target.

## Test/build signals
- Runtime stdout is part of the pass condition, with expected transcript fragments such as a == b\r*\na != c\r*\n.
- The testcase requests extra compiler options -w, which are part of reproducing the intended behavior.
- The harness ultimately interprets the `main` return value as the process exit code, so the final expression encodes success or failure.
- C-library output calls provide a secondary build/run signal by making the chosen control-flow path externally visible.
