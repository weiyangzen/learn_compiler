# Research: sources/gcc/gcc/rust/backend/rust-compile-asm.h

## Purpose
This header declares the lowering helpers for Rust inline assembly expressions. It separates generic Rust `asm!` lowering from LLVM-style inline asm lowering.

## Important APIs/Data Structures
- `CompileAsm` lowers `HIR::InlineAsm`.
- `CompileLlvmAsm` lowers `HIR::LlvmInlineAsm`.
- `CompileAsm::tree_codegen_asm()` and `CompileLlvmAsm::tree_codegen_asm()` are the public entrypoints.
- `CompileAsm` breaks assembly construction into string, outputs, inputs, clobbers, and labels, matching GCC `ASM_EXPR` operand layout.

## Control Flow
- Callers instantiate the compiler with a shared `Context*`.
- `tree_codegen_asm()` produces a GCC `tree` representing an `ASM_EXPR`.
- Internal helpers build the operand trees for the five major asm components before the result is returned to the enclosing statement/expression compiler.

## Dependencies
- Inherits from `HIRCompileBase`, so it has access to general backend utilities and the shared compile context.
- Includes `rust-hir-visitor.h` to reference HIR inline-asm node types.

## Integration Points
- `rust-compile-expr.cc` routes `HIR::InlineAsm` and `HIR::LlvmInlineAsm` nodes into these classes and emits the resulting `ASM_EXPR` as statements.
- The generated trees must match GCC’s expectations for `ASM_EXPR`, including operand positions and flags.

## Risks
- The API exposes a narrowly modeled GCC operand layout; if Rust asm semantics grow beyond those assumptions, this interface will need extension.
- Clobbers and labels are declared in the interface, but the current implementation coverage is incomplete for standard `asm!`.

## Test/Build Signals
- The split between normal asm and LLVM asm signals two partially overlapping code paths that should be exercised independently.
- There are no validation helpers in the header; failures will surface later as malformed GCC trees or backend compile errors.
