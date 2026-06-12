# Research: sources/gcc/gcc/rust/expand/rust-macro-builtins.cc

## Purpose
Central registry for builtin macros and derive names. It maps textual macro names to `BuiltinMacro` enum values and to the transcriber functions used by the expansion pipeline.

## Important APIs/Data Structures
- `MacroBuiltin::builtins`: `BiMap<std::string, BuiltinMacro>` covering normal macros and derive names.
- `MacroBuiltin::builtin_transcribers`: `unordered_map<string, MacroTranscriberFunc>` used by the expander.
- Factories `format_args_maker`, `inline_asm_maker`, `inline_llvm_asm_maker`: bind parameters into handler closures.
- `builtin_macro_from_string(...)`: reverse lookup helper.
- `MacroBuiltin::sorry(...)`: generic unimplemented-builtin handler.
- `MacroBuiltin::proc_macro_builtin(...)`: error path for attempting to invoke derive builtins like normal macros.

## Control Flow
At static initialization, the file populates the builtin name map and the handler map. Normal builtin names point to concrete handlers from other files. Unimplemented builtins point to `sorry`, which emits `rust_sorry_at`. Derive names point to `proc_macro_builtin`; they should never be invoked as regular macros because derive expansion is handled separately by `ExpandVisitor` and `DeriveVisitor::derive`. `builtin_macro_from_string` asserts that the lookup succeeds and returns the enum.

## Dependencies
- `expected.h`, `libproc_macro_internal/tokenstream.h`, `optional.h`, `rust-ast-full-decls.h`, `rust-builtin-ast-nodes.h`, `rust-expand-format-args.h`, `rust-token-converter.h`, `rust-system.h`, `rust-macro-builtins.h`, `rust-ast-fragment.h`, `rust-ast.h`, `rust-cfg-strip.h`, `rust-diagnostics.h`, `rust-expr.h`, `rust-lex.h`, `rust-macro-invoc-lexer.h`, `rust-macro.h`, `rust-parse.h`, `rust-session-manager.h`, `rust-attribute-values.h`, `rust-fmt.h`, `rust-token.h`, `rust-macro-builtins-helpers.h`.

## Integration Points
- Serves as the lookup layer used by macro expansion and by builtin derive dispatch checks.
- Connects name resolution in macro parsing to concrete transcribers implemented across the other builtin files in this subset.

## Risks
- There are visible mapping anomalies: `"llvm_asm"` is mapped to `BuiltinMacro::Asm`, and `"RustcEncodable"`/`"RustcDecodable"` appear reversed in `builtins`. Even if harmless in current flows, they are maintenance hazards.
- Static initialization spreads builtin behavior across many files, so missing registry updates are easy to introduce.
- `builtin_macro_from_string` asserts presence rather than returning a graceful failure.

## Test/Build Signals
- Unimplemented builtins produce `rust_sorry_at`.
- Direct invocation of derive builtins produces `rust_error_at`.
- Registry correctness is a foundational build signal; mis-registered names would break expansion before later semantic phases.
