# Research: sources/gcc/gcc/rust/expand/rust-macro-builtins-offset-of.cc

## Purpose
Implements parsing for builtin `offset_of!`, producing an `AST::OffsetOf` node from a type and field name.

## Important APIs/Data Structures
- `MacroBuiltin::offset_of_handler(...)`: sole handler.
- `MacroInvocLexer` + `Parser<MacroInvocLexer>` for token-tree parsing.
- `AST::OffsetOf`: produced AST node.

## Control Flow
The handler lexes the macro tokens, uses `macro_end_token` to set delimiter expectations, parses a type, skips to the comma on failure so it can still attempt field parsing, then parses an identifier-or-keyword token for the field. If both parts are valid, it optionally consumes a trailing comma and returns a fragment containing `AST::OffsetOf(type, field, locus)`. Otherwise it emits diagnostics and returns `nullopt`.

## Dependencies
- `optional.h`, `rust-ast-fragment.h`, `rust-ast.h`, `rust-builtin-ast-nodes.h`, `rust-diagnostics.h`, `rust-macro-builtins-helpers.h`, `rust-macro-builtins.h`, `rust-macro-invoc-lexer.h`, `rust-parse.h`.

## Integration Points
- Registered in `rust-macro-builtins.cc` even though comments note it is not part of Rust 1.49 and exists for Rust-for-Linux compatibility.
- Produces a dedicated builtin AST node rather than lowering immediately to arithmetic.

## Risks
- The handler does not support eager macro expansion in the type position yet; the FIXME explicitly calls this out.
- It assumes the field is a single identifier token, so nested paths or tuple indices are not represented.
- Returns `tl::nullopt` instead of an error fragment on parse failure, so caller behavior must handle that path carefully.

## Test/Build Signals
- Emits explicit diagnostics for bad type and field arguments.
- Successful expansion can be recognized by an `AST::OffsetOf` node in the resulting fragment.
