# Research: sources/cmake/Utilities/cmnghttp2/lib/sfparse.h

## Purpose
`sfparse.h` declares the public C interface for the structured-field parser implemented in `sfparse.c`. It defines the parser object, value and vector containers, error codes, supported value kinds, and helper functions for post-parse decoding.

## Important APIs/Data Structures
- `sfparse_type`: boolean, integer, decimal, string, token, byte sequence, inner list, date, display string.
- Error macros:
  - `SFPARSE_ERR_PARSE`
  - `SFPARSE_ERR_EOF`
- `sfparse_vec`: byte pointer plus length.
- `sfparse_decimal`: numerator/denominator pair.
- `sfparse_value`: tagged union holding boolean, integer/date, decimal, or byte-vector data plus `flags`.
- `SFPARSE_VALUE_FLAG_ESCAPED_STRING`: marks strings requiring unescape processing.
- `sfparse_parser`: opaque-ish parser cursor with private fields.
- Functions:
  - parser lifecycle/iteration: `sfparse_parser_init`, `sfparse_parser_param`, `sfparse_parser_dict`, `sfparse_parser_list`, `sfparse_parser_item`, `sfparse_parser_inner_list`
  - decode helpers: `sfparse_unescape`, `sfparse_base64decode`, `sfparse_pctdecode`

## Control Flow
The header documents an iterator-based control-flow contract rather than one-shot parsing. Callers initialize a parser with raw bytes, then repeatedly call the appropriate container reader until it returns `SFPARSE_ERR_EOF`. For values that expose parameters or inner lists, callers switch into `sfparse_parser_param` or `sfparse_parser_inner_list` iteration before resuming the outer loop. `sfparse_parser_item` is special: callers should invoke it a second time expecting EOF to confirm there is no trailing data.

## Dependencies
- Cross-platform integer headers, with an MSVC compatibility branch for older compilers.
- `<sys/types.h>` and `<stddef.h>`.

## Integration Points
- Designed for embedders that need structured-field parsing without pulling in the rest of nghttp2.
- The value and vector types are lightweight enough to pass across parser/consumer boundaries without extra allocation.
- Decode helpers allow consumers to keep zero-copy references until a field actually needs materialization.

## Risks
- Many API contracts are caller-sensitive: some functions are only valid after specific prior parse results.
- The header repeatedly warns that decode helpers are only defined for vectors produced by the parser in the corresponding value type.
- Because duplicate dictionary keys are not rejected, higher layers must enforce uniqueness where required semantically.

## Test/Build Signals
- The extensive doc comments act as a direct usage specification and negative-test guide.
- Version portability support for older MSVC indicates this header is meant to compile in varied environments, which should be reflected in CI coverage.
