# Research: sources/babeltrace/tests/utils/python/vendor/normand.py

Source group: `group-000047-42aa2ec539a4`
Grouped report: `Docs/researches/groups/group-000047-42aa2ec539a4_research.md`

## `sources/babeltrace/tests/utils/python/vendor/normand.py`
- Purpose: self-contained vendored Normand parser/generator and CLI for turning a compact DSL into binary data; supports bytes, strings, fixed-width numbers, LEB128, labels, offsets, alignment/fill, groups, repetition, conditionals, transforms, and macros.
- Important symbols: `TextLocation`, `ParseError`/`ParseErrorMessage`, item AST classes (`_Byte`, `_FlNum`, `_Rep`, `_Cond`, `_Trans`, `_MacroDef`, `_MacroExp`), `_Parser` for syntax parsing, `_Gen` for byte generation with deferred fixed-width label resolution, `ByteOrder`, `ParseResult`, and public `parse()`.
- Dependencies/integration: pure stdlib (`ast`, `re`, `struct`, `base64`, `gzip`, `bz2`, `quopri`, `argparse`); packaged under `tests/utils/python/vendor`, so it is meant to be reused by Python-side tests without external installs.
- Risks/study notes: expression evaluation uses `eval()` after AST name validation, but `_NodeVisitor` intentionally skips call target names, so callable access is comparatively permissive; fixed-width numbers over 8 bits require a byte order to be defined; deferred `_FlNum` resolution is blocked inside transformation blocks; parser error reporting is location-rich and stacked to preserve macro-expansion context.
