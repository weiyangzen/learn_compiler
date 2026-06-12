# Research: sources/dtc/convert-dtsv0-lexer.l

## Purpose
Implements a flex-based source-to-source converter that rewrites legacy DTS v0 syntax into DTS v1 text, preserving most input verbatim while normalizing numeric formatting, references, and header forms.

## Important APIs/Data Structures
- Lexer states: `BYTESTRING` and `PROPNODENAME`.
- Conversion state variables: `v1_tagged`, `cbase`, `saw_hyphen`, `last_val`, and `last_name`.
- `guess_table[]` maps property-name patterns to preferred output bases/widths.
- `convert_file()` drives per-file conversion from input to a sibling output with `v1` suffix.

## Control Flow
- The lexer echoes most text directly but intercepts legacy constructs.
- It inserts `/dts-v1/;` when needed, rejects already-v1 input, converts numeric literals according to current base and guessed formatting rules, normalizes path references to `&{...}`, and tracks property names to influence numeric rendering.
- `main()` parses only common usage flags, then converts each filename argument in sequence.

## Dependencies
- Flex runtime globals `yyin`, `yyout`, and `yylex()`.
- Shared source-position/util headers for `xmalloc`, `xstrdup`, `die`, and option handling.
- Standard C library and `fnmatch()` for property-pattern matching.

## Integration Points
- Built as the standalone `convert-dtsv0` tool through the make build.
- Shares `srcpos.c` and `util.c` support per `Makefile.convert-dtsv0`.

## Risks
- This is token-stream rewriting, not full parsing, so malformed or corner-case legacy syntax may be preserved incorrectly.
- Formatting heuristics depend on `guess_table`; unsupported property names may be rendered in unintuitive bases or widths.
- Output filenames are created by appending `v1`, which is simple but inflexible.

## Test/Build Signals
- Included in the legacy build manifest for `convert-dtsv0`.
- CI compilation of the utility is the main signal in the listed subset; no dedicated converter tests are shown here.
