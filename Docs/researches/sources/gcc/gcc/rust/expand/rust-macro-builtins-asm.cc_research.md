# Research: sources/gcc/gcc/rust/expand/rust-macro-builtins-asm.cc

## Purpose
Implements parsing and AST construction for builtin `asm!`, `global_asm!`, and legacy `llvm_asm!` macro invocations.

## Important APIs/Data Structures
- `parse_asm(...)` and `parse_llvm_asm(...)`: top-level transcribers returning `AST::Fragment`.
- `InlineAsmContext` / `LlvmAsmContext`: mutable parse contexts holding the target AST node, parser, and delimiter token.
- Operand parsers: `parse_reg_operand_*`, `parse_clobber_abi`, `parse_options`, `parse_asm_arg`.
- Template handling: `parse_format_strings`, `expand_inline_asm_strings`, `parse_llvm_templates`.
- Utility helpers: `strip_double_quotes`, `parse_reg`, `parse_format_string`, `check_identifier`.
- `MacroBuiltin::asm_handler` and `MacroBuiltin::llvm_asm_handler`: transcriber entry points.

## Control Flow
For modern inline asm, `parse_asm` lexes the invocation token tree, creates an `AST::InlineAsm`, then chains `parse_format_strings -> parse_asm_arg -> validate -> expand_inline_asm_strings`. If successful, it wraps the resulting asm expression as either an `Expr` or `ExprStmt` depending on semicolon context. `parse_asm_arg` loops through operands, `clobber_abi`, and `options`, delegating to operand-specific parsers that append `InlineAsmOperand` variants. `expand_inline_asm_strings` reuses formatting-piece parsing to rewrite placeholders into `%<idx>` form. The `llvm_asm!` path follows a simpler colon-separated parser that accumulates templates, outputs, inputs, clobbers, and options.

## Dependencies
- `rust-macro-builtins-asm.h`, `expected.h`, `rust-ast-fragment.h`, `rust-ast.h`, `rust-fmt.h`, `rust-stmt.h`, `rust-parse.h`.
- Uses `MacroInvocLexer`, parser token IDs, and AST inline-asm node types.

## Integration Points
- Registered from `rust-macro-builtins.cc` via handler factories.
- Produces fragments consumed by `ExpandVisitor` like any other builtin macro expansion.

## Risks
- This file has the densest concentration of TODOs, `rust_unreachable()`, and partial implementations in the subset.
- `validate` is currently a stub that returns success unchanged, so many semantic constraints are deferred or missing.
- Features like `lateout`, parts of `inout`, `const`, `sym`, named placeholders, and some error paths are incomplete or intentionally unreachable.
- The parser is stateful and manually recovers across committed vs non-committed errors, so control-flow mistakes could yield hard-to-debug partial parses.

## Test/Build Signals
- Many user-visible `rust_error_at` diagnostics for malformed asm syntax.
- Numerous `rust_unreachable()` calls indicate incomplete feature branches and act as hard internal failure signals.
- Successful expansion produces concrete `AST::InlineAsm` or `AST::LlvmInlineAsm` fragments, optionally wrapped as statements when semicoloned.
