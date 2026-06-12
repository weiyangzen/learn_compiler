# Research: sources/gcc/gcc/rust/expand/rust-macro-builtins-asm.h

## Purpose
Declares the parser contexts, helper functions, and entry points used to implement builtin inline assembly macros.

## Important APIs/Data Structures
- `enum InlineAsmParseError { COMMITTED, NONCOMMITED }`: parse-recovery contract.
- `class InlineAsmContext`: state for modern `asm!` parsing, including flags like `allow_templates` and `is_explicit`.
- `class LlvmAsmContext`: reduced state for `llvm_asm!`.
- Top-level parsers: `parse_asm`, `parse_llvm_asm`.
- Helper declarations for format strings, options, register parsing, operand parsing, and LLVM sections.

## Control Flow
The interface encodes a parser-combinator style workflow: most helpers return `tl::expected<InlineAsmContext, InlineAsmParseError>`, allowing the caller to chain parsing steps and distinguish committed failures from backtrackable ones.

## Dependencies
- `rust-ast-fragment.h`, `rust-macro-builtins.h`, `rust-macro-builtins-helpers.h`, `expected.h`, `rust-macro-invoc-lexer.h`, `rust/ast/rust-expr.h`, `system.h`.

## Integration Points
- Included by `rust-macro-builtins.cc` through the implementation file that provides the builtin handlers.
- Bridges token-tree parsing and concrete AST inline-asm node construction.

## Risks
- The API surface is broad and partially Rustc-inspired, which raises maintenance cost.
- Several helpers operate by mutating parser state and shared context in place, so call ordering is part of the contract even where not encoded in types.

## Test/Build Signals
No tests declared here. The main signal is whether chained parser helpers can construct a valid `AST::Fragment` without hitting committed error paths.
