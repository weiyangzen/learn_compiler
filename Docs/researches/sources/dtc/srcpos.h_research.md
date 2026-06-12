# Research: sources/dtc/srcpos.h

## Purpose
Declares the source-file and source-position interface used by DTC parsing code. It defines the state structures, exposes file-open/search-path APIs, and bridges the parser location type (`YYLTYPE`) to DTC-specific source tracking.

## Important APIs/Data Structures
- `struct srcfile_state` records the active FILE pointer, file name, containing directory, current line/column, and the previous source on the include stack.
- `struct srcpos` stores first/last line+column pairs plus the owning `srcfile_state` and an optional `next` pointer for composed location lists.
- `YYLTYPE` is aliased to `struct srcpos`, and `YYLLOC_DEFAULT` is overridden so parser reductions preserve DTC’s richer location model.
- Declares file-management routines (`srcfile_relative_open`, `srcfile_push`, `srcfile_pop`, `srcfile_add_search_path`) and formatting/error routines (`srcpos_string*`, `srcpos_error*`, `srcpos_set_line`).

## Control Flow
- This is a header, so its control role is declarative: callers include it, the parser uses the `YYLLOC_DEFAULT` macro during reductions, and runtime behavior is provided by `srcpos.c`.
- The macro logic explicitly handles both empty and non-empty grammar productions, ensuring line/column/file propagation even when no tokens are reduced.

## Dependencies
- Includes `stdio.h`, `stdbool.h`, and `util.h`.
- The `PRINTF` attribute macro from `util.h` shapes compile-time format checking for the exported variadic error helpers.

## Integration Points
- Tight coupling to `srcpos.c`, which supplies every declared symbol.
- Tight coupling to parser generators via `YYLTYPE` and `YYLLOC_DEFAULT`; parser grammar changes that assume default Bison locations would need to preserve this contract.

## Risks
- Because parser location semantics are macro-driven here, subtle changes to reduction behavior can break diagnostics without touching the implementation file.
- `struct srcpos` uses linked chaining through `next`, so ownership/lifetime rules must stay aligned with the copy/free strategy in `srcpos.c`.

## Test/Build Signals
- project support file rather than a standalone test.
- No dedicated signal in the listed test harness is visible here; behavior is validated indirectly by consumers.
