# Research: sources/gcc/gcc/rust/parse/rust-cfg-parser.cc

## Purpose
`rust-cfg-parser.cc` implements parsing for the `-frust-cfg` command-line option. It accepts either a bare identifier key or a `key="value"` pair and normalizes the result into separate `key` and `value` strings.

## Important APIs/Data Structures
- `bool Rust::parse_cfg_option(std::string &input, std::string &key, std::string &value)` is the only production API in the file.
- The implementation constructs a `Lexer` over the raw option string and a `Parser<Lexer>` over that lexer.
- It relies on token IDs such as `IDENTIFIER`, `END_OF_FILE`, and `EQUAL`, and on `Parser<Lexer>::parse_literal_expr()` to parse the right-hand side.
- The selftest section defines `selftest::rust_cfg_parser_test()` behind `#if CHECKING_P`.

## Control Flow
- The function clears both output strings first, then lexes/parses the input.
- It requires the first token to be `IDENTIFIER`; otherwise it immediately returns `false`.
- After storing the key and consuming the identifier, it branches on the next token:
- `END_OF_FILE` means a valid key with no value.
- `EQUAL` triggers literal-expression parsing; failure to parse a literal, or parsing any non-string literal, returns `false`.
- Any other trailing token also returns `false`.
- On success with a string literal, it extracts the literal payload via `as_string()` and returns `true`.
- The selftest routine exercises both valid and invalid forms, including missing keys, missing values, non-string literals, and invalid identifier spelling like kebab-case.

## Dependencies
- Includes `rust-cfg-parser.h`, `rust-lex.h`, `rust-parse.h`, `rust-session-manager.h`, and `selftest.h`.
- Depends on the lexer/parser stack and AST literal typing (`AST::Literal::LitType::STRING`).
- Uses `rust_assert` for internal token-skipping assumptions.

## Integration Points
- This is a narrow bridge between driver/session option handling and the Rust lexer/parser infrastructure.
- It reuses expression literal parsing rather than reimplementing string-literal syntax for command-line cfg values.
- The embedded selftest integrates with GCC's `CHECKING_P` selftest framework.

## Risks
- The grammar accepted in practice is narrower than generic literal syntax: only string literals pass, so any future expansion of cfg semantics requires changes here.
- The routine mutates `key` and `value` even on failure by clearing them up front and potentially assigning `key` before discovering invalid trailing syntax.
- Because it instantiates the full parser stack for a tiny grammar, behavior changes in lexer or literal parsing can affect option acceptance.

## Test/Build Signals
- The file contains explicit selftests for success and failure cases, which is the strongest local validation signal in this work item.
- Build success depends on `Lexer`, `Parser<Lexer>`, and literal AST APIs remaining compatible.
- Good regression coverage is already sketched by the selftest cases: bare keys, quoted string values, invalid bare values, missing operands, and malformed identifiers.
