# Research: sources/gcc/gcc/rust/checks/errors/feature/contrib/scan.l

## Purpose
This flex lexer tokenizes the subset of Rust macro syntax needed by `parse.y` to extract feature definitions from upstream Rust source.

## Important APIs/Data Structures
- Defines start conditions `INSIDE` and `COMMENT`.
- Tracks nesting depth with `p_count` so it knows when the `declare_features!` invocation ends.
- Produces tokens for punctuation, option keywords, feature-state keywords, edition markers, identifiers, integers, and string literals.

## Control Flow
- The lexer ignores all input until it sees `declare_features!`, then enters `INSIDE`.
- Parentheses increment/decrement `p_count`; once the count reaches zero, scanning returns to the default state.
- `//` comments switch into `COMMENT`, which skips until newline.
- Unexpected characters inside the macro cause an immediate error and process exit.

## Dependencies
- Includes the parser header `parse.h`.
- Compiled by flex/lex into `build/scan.c`.

## Integration Points
- Supplies tokens consumed by `parse.y`.
- Forms the front-end of the `build/feature-extract` generation tool.

## Risks
- Token rules are tailored to a narrow syntax window and may break if upstream Rust changes macro formatting or accepted literal forms.
- Strings are matched with a simple `\"[^\"]+\"` pattern and do not handle more complex literal forms.

## Test/Build Signals
- Lexer generation/build success is required by the makefile.
- Runtime failures surface as parser errors or explicit “unrecognized character” diagnostics during header regeneration.
