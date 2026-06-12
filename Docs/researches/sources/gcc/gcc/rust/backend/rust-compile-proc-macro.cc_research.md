# Research: sources/gcc/gcc/rust/backend/rust-compile-proc-macro.cc

## Purpose
Builds the backend metadata objects and exported symbols required for Rust procedural macro crates. The file turns the compiler’s collected macro registrations into GCC `tree` globals whose layout must match `libproc_macro_internal/proc_macro.h`.

## Important APIs/Data Structures
- `GCCRS_PROC_MACRO_SYMBOL_PREFIX` prefixes hidden helper globals.
- Anonymous `build` namespace creates GCC types for derive, bang, attribute, payload union, tagged proc-macro records, the proc-macro buffer, and the exported entrypoint reference.
- Anonymous `init` namespace builds constructor trees for `CustomDeriveInfo`, function-like macros, tagged union members, and the top-level proc-macro array.
- `CompileCrate::add_proc_macro_symbols()` is the integration entry point that emits globals into the crate.

## Control Flow
- Type builders first synthesize record/union shapes matching the runtime ABI.
- Initializers then walk `Context` collections: derive macros, attribute macros, then bang macros, preserving tag order expected by `ProcMacro::ProcmacroTag`.
- `add_proc_macro_symbols()` computes total macro count, allocates a hidden proc-macro buffer global, initializes it with the constructed array, then emits a public declaration symbol that points at that buffer.
- Derive macros with helper attributes allocate a separate hidden global string array and store its address in the derive record.

## Dependencies
- Includes `libproc_macro_internal/proc_macro.h` for the runtime-side structure contract.
- Uses `rust-compile-context.h` and `Context` accessors such as `get_derive_proc_macros()`, `get_attribute_proc_macros()`, and `get_bang_proc_macros()`.
- Reuses `Backend` helpers for struct/union/array types, global variables, and constructor expressions.
- Uses `generate_proc_macro_decls_symbol(...)` from the wider compile subsystem to name the exported entrypoint.

## Integration Points
- Invoked from `CompileCrate::go()` only when session target crate type is `PROC_MACRO`.
- Depends on earlier compilation passes to have already registered macro functions and derive metadata in `Context`.
- The resulting symbol layout is consumed externally by the proc-macro runtime loader, so this file is ABI-facing rather than purely internal.

## Risks
- Layout drift from `proc_macro.h` is the central risk; field order and tag ordering are hard-coded and must remain synchronized.
- The declaration symbol currently uses a placeholder stable crate id (`0`), marked `FIXME`, which can become a naming or collision issue.
- An empty attribute list stores a null pointer instead of an empty array; that contract must match the runtime reader.
- The file assumes backend constructor expressions preserve the intended union member index and visibility semantics.

## Test/Build Signals
- Effective validation requires proc-macro crate tests that inspect exported symbols or load the produced shared library.
- Build-time failures here would likely appear as wrong symbol visibility, loader failures, or runtime deserialization mismatches rather than syntax errors.
- The heavy inline comments around ABI shapes are a maintenance signal: tests should pin representative derive, attribute, and bang macro crates.
