# Research: sources/cmake/Source/LexerParser/cmCTestResourceGroupsLexer.h

## Purpose
This file is the generated public header for the CTest resource-groups lexer. It publishes the reentrant Flex scanner interface, exported start-condition constants, buffer-management functions, and accessor APIs needed by the rest of CMake to drive `cmCTestResourceGroupsLexer.cxx` without exposing the full scanner internals.

## Important APIs/Data Structures
- `typedef void* yyscan_t`: opaque scanner handle used by all exported functions.
- `typedef struct yy_buffer_state* YY_BUFFER_STATE`: opaque input-buffer handle.
- `struct yy_buffer_state`: generated buffer record containing `FILE*`, character buffer pointers, buffer size, ownership flags, line/column counters, and fill status.
- `int yylex(yyscan_t yyscanner)`: declared through `YY_DECL`, macro-renamed to `cmCTestResourceGroups_yylex`.
- Lifecycle APIs: `yylex_init`, `yylex_init_extra`, `yylex_destroy`.
- Accessors/mutators: `yyget_extra`, `yyset_extra`, `yyget_in`, `yyset_in`, `yyget_out`, `yyset_out`, `yyget_leng`, `yyget_text`, `yyget_lineno`, `yyset_lineno`, `yyget_column`, `yyset_column`, `yyget_debug`, `yyset_debug`.
- Buffer APIs: `yyrestart`, `yy_switch_to_buffer`, `yy_create_buffer`, `yy_delete_buffer`, `yy_flush_buffer`, `yypush_buffer_state`, `yypop_buffer_state`, `yy_scan_buffer`, `yy_scan_string`, `yy_scan_bytes`.
- Exported start conditions under `YY_HEADER_EXPORT_START_CONDITIONS`: `INITIAL`, `RESOURCE_GROUPS_START`, `RESOURCE_GROUPS_END`, `RESOURCE_START`, `RESOURCE_COUNT`, `RESOURCE_END`.

## Control Flow
This header does not execute parse logic itself, but it defines how callers control scanner flow:
- Create a scanner with `yylex_init` or `yylex_init_extra`.
- Optionally attach external parser state through `yyset_extra` or directly via `yylex_init_extra`.
- Provide input through `yyset_in` for file streams or `yy_scan_*` helpers for memory buffers.
- Call `cmCTestResourceGroups_yylex` repeatedly or through a higher-level parser wrapper.
- Read scanner text/position data through accessors if diagnostics or instrumentation need it.
- Destroy the scanner with `yylex_destroy` to release state and buffers.

The start-condition constants also reveal the high-level state machine shape used by the implementation, even though the actual transitions live in the generated `.cxx`.

## Dependencies
- Entirely depends on generated Flex runtime conventions.
- Uses `size_t` and `FILE*` through the generated declarations.
- Relies on macro renaming to isolate this lexer from other scanners in the same build by prefixing exported names with `cmCTestResourceGroups_yy`.
- Assumes an external `YY_EXTRA_TYPE`; if not provided earlier, it defaults to `void*`.

## Integration Points
- Any higher-level parser or helper that drives CTest resource-group lexing includes this header to obtain scanner prototypes and opaque types.
- `yyextra` is the key integration seam because the implementation expects that extra payload to be a helper object with resource-group emission methods.
- The header supports both stream-driven and in-memory scanning, which is relevant for tests, command-line parsing, or parser helpers that tokenize strings directly.
- Since the names are macro-prefixed, this lexer can coexist with other generated scanners in the same binary without symbol collisions.

## Risks
- Because this is generated, manual edits will not survive regeneration.
- `YY_EXTRA_TYPE` defaults to `void*`, so type safety at the API boundary is weak; misuse of `yyextra` will not be caught here.
- The header exposes Flex internals such as start conditions and buffer types, which couples downstream code to the generated scanner contract.
- The accessor-heavy interface can tempt callers to depend on low-level scanner state, increasing regeneration and portability risk.

## Test/Build Signals
- The file structure clearly matches Flex 2.6.4 output, which is a useful provenance signal for reproducing builds.
- The start-condition export list confirms that the corresponding `.in.l` file was built with named lexer states and reentrant mode enabled.
- Successful compilation depends on keeping this header synchronized with the generated `.cxx`; the regeneration command embedded in the sibling sources is therefore part of the effective build contract.
