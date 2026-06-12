# Research: sources/gcc/gcc/rust/checks/lints/rust-lint-unused-var.h

## Purpose
Declares the tree-level `UnusedVariables` lint wrapper for checking unused declarations in the GCC compile context.

## Important APIs/data structures
- `class UnusedVariables` with one public static method: `Lint(Compile::Context &ctx)`.
- Depends on `Compile::Context`, which is the source of function, variable, and constant declarations.

## Control flow
The header suggests a simple one-shot utility API rather than a stateful visitor class: clients pass a compile context, and the implementation scans declarations and emits warnings.

## Dependencies
- `rust-compile-context.h`.

## Integration points
- Sits on the GCC-lowering side of the Rust front end, after declarations have been materialized in `Compile::Context`.

## Risks
- Minimal interface hides all policy details in the implementation, so any callers needing configuration or filtering have no extension point.

## Test/build signals
- Compilation here depends on `Compile::Context` remaining stable.
- Tests should validate that the one-shot API can be invoked after lowering without extra setup.
