# Research: sources/cmake/Source/CursesDialog/form/frm_req_name.c

## Purpose
`frm_req_name.c` is the name registry for form request codes. It lets applications translate between numeric `REQ_*` values and human-readable request names.

## Important APIs/Data Structures
- Exported APIs: `form_request_name`, `form_request_by_name`.
- Static table: `request_names[]`, indexed by `request - MIN_FORM_COMMAND`.
- `A_SIZE` captures the table length.

## Control Flow
- `form_request_name` bounds-checks the request code, sets `E_BAD_ARGUMENT` on failure, otherwise returns the static string.
- `form_request_by_name` uppercases the supplied name into a fixed 16-byte buffer and sequentially scans `request_names[]` with `strncmp`; on match it returns the corresponding request id, otherwise `E_NO_MATCH`.

## Dependencies
- Includes `form.priv.h`.
- Uses `MIN_FORM_COMMAND`, `MAX_FORM_COMMAND`, `SET_ERROR`, `RETURN`, `strncpy`, `strncmp`, and `toupper`.

## Integration Points
- The returned request codes must stay aligned with the `bindings[]` dispatch table in `frm_driver.c`.
- This file is a lookup convenience layer for applications or higher-level parsers that want symbolic request names.

## Risks
- The 16-byte local buffer can be left without an explicit terminator when the input name is long; the later fixed-length comparison avoids an obvious overflow, but long inputs can still behave as truncated aliases.
- The mapping is manually maintained; any future addition to the request enum requires updates both here and in `frm_driver.c`.

## Test/Build Signals
- No conditional compilation and minimal dependencies.
- Regression checks should confirm every `REQ_*` in the supported range round-trips through name lookup and that invalid codes set `errno` consistently.
