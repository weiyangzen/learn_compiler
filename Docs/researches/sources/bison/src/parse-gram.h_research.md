# Research: sources/bison/src/parse-gram.h

## Purpose
`parse-gram.h` is the generated public interface for Bison's grammar parser. It defines the token kinds, semantic-value union, location type, parser entry point, and small helper APIs that the scanner and reader layers need to drive parsing.

## Important APIs/Data Structures
- `enum gram_tokentype` defines all lexical tokens accepted by the grammar parser, including directives like `PERCENT_TOKEN`, `PERCENT_DEFINE`, `PERCENT_START`, grammar punctuation, and literal/token classes.
- `typedef union GRAM_STYPE` is the semantic-value carrier. It stores:
  - scalar directive data such as `assoc`, `int`, `unsigned char`, `param_type`,
  - pointer types such as `symbol *`, `symbol_list *`, `named_ref *`, and strings,
  - `uniqstr` values for identifiers and tags,
  - `value_type` records used for `%define` values.
- `struct GRAM_LTYPE` records parser source positions.
- `int gram_parse(void)` is the parser entry point.
- `void parser_init(void)` and `void parser_free(void)` expose helper lifecycle needed by the grammar implementation.
- `extern int gram_debug` is conditionally exposed when trace support is enabled.

## Control Flow
- The header itself has no runtime logic, but it shapes control flow between scanner and parser:
  - scanner code must emit tokens from `gram_tokentype`,
  - scanner semantic values must populate the matching `GRAM_STYPE` members,
  - `reader.c` calls `gram_parse()` and relies on the actions embedded in the generated parser.
- The grammar parser uses `GRAM_LTYPE` for diagnostics and for passing locations into `reader.c` rule-construction helpers.

## Dependencies
- `%code requires` content pulls in `symlist.h`, `symtab.h`, and `muscle-tab.h`, so consumers inherit these type dependencies.
- The `param_type` enum and `value_type` struct are duplicated from the grammar source into the generated API because scanner/parser users need consistent semantic-value layouts.
- Downstream code also relies on GNU Bison-generated macros such as `GRAM_STYPE_IS_DECLARED` and `GRAM_LTYPE_IS_DECLARED`.

## Integration Points
- Included by `reader.h`, which makes the parser token/value/location types visible to the grammar-reading subsystem.
- Included transitively by scanner code so lexer actions can write `GRAM_STYPE`.
- Serves as the stable contract between generated parser implementation `parse-gram.c` and the rest of the source tree.

## Risks
- Because it is generated, editing it directly is not durable.
- Any mismatch between scanner token emission and this header's token enum or union members will fail at runtime in hard-to-diagnose ways.
- The header exposes many grammar-internal semantic variants; accidental consumer dependence on generated-private details can make regeneration fragile.

## Test/Build Signals
- Regeneration from `parse-gram.y` should keep this header synchronized with `parse-gram.c`.
- Build failures here usually indicate stale generated files, incompatible scanner code, or changes to required semantic types.
- Successful parsing of Bison grammar files is the practical integration test that `GRAM_STYPE`, tokens, and `GRAM_LTYPE` still match lexer and parser expectations.
