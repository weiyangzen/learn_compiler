# Research: sources/cmake/Utilities/cmnghttp2/lib/sfparse.c

## Purpose
`sfparse.c` implements a full parser and decoder toolkit for HTTP Structured Field Values. It handles dictionaries, lists, single items, inner lists, parameters, strings, tokens, decimals, byte sequences, booleans, dates, display strings, and post-parse decoding utilities for escapes, base64, and percent-encoding.

## Important APIs/Data Structures
- Parser entry points:
  - `sfparse_parser_init`
  - `sfparse_parser_dict`
  - `sfparse_parser_list`
  - `sfparse_parser_item`
  - `sfparse_parser_inner_list`
  - `sfparse_parser_param`
- Decoding helpers:
  - `sfparse_unescape`
  - `sfparse_base64decode`
  - `sfparse_pctdecode`
- Core internal parsers:
  - `parser_key`, `parser_number`, `parser_date`, `parser_string`, `parser_token`, `parser_byteseq`, `parser_boolean`, `parser_dispstring`, `parser_bare_item`
- Parser state is carried by `sfparse_parser { pos, end, state }`, with state bits split between container kind and operation phase.
- SIMD helpers under `__AVX2__` accelerate scanning for invalid/terminating characters in keys, strings, tokens, and byte sequences.
- UTF-8 validation for display strings uses Hoehrmann's DFA table.

## Control Flow
The parser is incremental and stateful. `sfparse_parser_init` seeds `pos`, `end`, and `SFPARSE_STATE_INITIAL`. Each public parser function then advances based on current state:
- `sfparse_parser_dict` reads a key, then either an implicit boolean true or an explicit bare item / inner list after `=`.
- `sfparse_parser_list` reads either a bare item or begins an inner list after `(`.
- `sfparse_parser_item` enforces that the field contains exactly one top-level item and then EOF.
- `sfparse_parser_param` parses semicolon-prefixed parameters attached to the most recently read item or inner list.

Inner-list handling is a nested state machine: public readers may return a value of type `SFPARSE_TYPE_INNER_LIST`, after which callers iterate `sfparse_parser_inner_list` until `SFPARSE_ERR_EOF`, optionally parse inner-list parameters, then resume outer iteration. Primitive parsers validate syntax tightly: numbers enforce length and precision bounds, strings allow only specific escapes, byte sequences enforce base64 padding rules, and display strings enforce percent-decoding plus valid UTF-8.

## Dependencies
- `sfparse.h`
- Standard `string.h`, `assert.h`, `stdlib.h`
- Optional AVX2 intrinsics from `<immintrin.h>`

## Integration Points
- This parser is a reusable utility for any HTTP component in the vendored tree that needs RFC 8941-like structured field parsing.
- The decode helpers are intentionally separate from parse helpers, so callers can delay allocation and only decode fields they actually consume.
- The file is self-contained and does not depend on broader nghttp2 session state.

## Risks
- State-machine misuse is easy: callers must consume inner lists and parameters in the correct order or later parse calls will fail.
- Some invalid paths lead to `assert`/`abort` in logically unreachable states, so corrupted parser state is treated as programmer error rather than recoverable input failure.
- Decoding helpers assume valid parser-produced input and, in some cases, non-overlapping buffers.
- AVX2 fast paths must stay behaviorally identical to scalar paths; divergence would create platform-specific parse bugs.
- `sfparse_pctdecode` does not re-check `pctdecode`'s return value because it assumes parser-validated input.

## Test/Build Signals
- The file is rich in explicit parse-error returns (`SFPARSE_ERR_PARSE`, `SFPARSE_ERR_EOF`) that naturally support grammar-level unit tests.
- `assert` and `abort` guard impossible states, which is a strong signal that the public API is intended to be used as a disciplined iterator.
- Dual scalar/SIMD parsing paths imply the need for cross-architecture behavioral tests.
- The embedded UTF-8 DFA and base64 decoder create obvious fuzzing targets for malformed inputs.
