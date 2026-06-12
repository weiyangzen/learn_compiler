# Research: sources/gcc/gcc/rtlhash.cc

## Purpose
`rtlhash.cc` implements structural hashing for RTL expressions. Its single exported routine folds an `rtx` tree into an `inchash::hash` state so callers can memoize or compare RTL structure by hash rather than full tree walks.

## Important APIs/Data Structures
- `inchash::add_rtx(const_rtx x, hash &hstate)` is the only public implementation entry point in this file.
- The routine uses RTL metadata (`GET_CODE`, `GET_MODE`, `GET_RTX_FORMAT`, `GET_RTX_LENGTH`) to walk arbitrary nodes without hard-coding every shape.
- Special cases exist for scalar terminals and identity-bearing nodes such as `REG`, `CONST_INT`, `CONST_WIDE_INT`, `CONST_POLY_INT`, and `SYMBOL_REF`.

## Control Flow
- The function returns immediately for `NULL_RTX`.
- It always adds the node's `rtx_code` and `machine_mode` first, then switches on the code for special handling.
- Terminal-like nodes hash their payload and return early: register number for `REG`, integer payloads for `CONST_INT`/`CONST_WIDE_INT`/`CONST_POLY_INT`, and symbol strings for `SYMBOL_REF`.
- Some nodes intentionally hash only code+mode and no deeper identity, such as `LABEL_REF`, `DEBUG_EXPR`, `VALUE`, `SCRATCH`, `CONST_DOUBLE`, `CONST_FIXED`, `DEBUG_IMPLICIT_PTR`, and `DEBUG_PARAMETER_REF`.
- All remaining nodes are walked by format string. Scalar slots (`w`, `n`, `i`, `L`, `p`) hash immediate fields; vector slots (`V`, `E`) hash the element count and recurse over elements; `e` slots recurse over one child; string slots (`S`, `s`) hash the string when present.

## Dependencies
- Includes `rtl.h` for the RTL object model and `rtlhash.h` for the declaration.
- Uses the generic incremental hashing utility `inchash::hash`.
- Depends on target-independent RTL accessor macros like `XINT`, `XWINT`, `XLOC`, `SUBREG_BYTE`, `XVECLEN`, `XVECEXP`, `XEXP`, and `XSTR`.

## Integration Points
- Any subsystem that interns, caches, or compares RTL by shape can call `inchash::add_rtx` to feed a shared `inchash::hash`.
- The implementation is format-driven, so it stays aligned with `rtl.h`'s description of each `rtx_code` rather than with a specific pass.

## Risks
- Hash quality depends on matching RTL semantics. Nodes that intentionally ignore payload identity, like `LABEL_REF` or `SCRATCH`, can increase collisions if a caller assumes stronger uniqueness than the file provides.
- The string-field loop hashes `XSTR(x, 0)` for all `S`/`s` operands rather than `XSTR(x, i)`, which is structurally suspicious and could collapse distinct nodes that differ in later string operands.
- The routine is recursive; extremely deep RTL trees could stress stack depth, although normal GCC RTL shapes are usually moderate.

## Test/Build Signals
- The file is tiny and export-focused, so compile-time API usage is the primary signal.
- Because the implementation is deterministic and format-driven, regressions would likely appear indirectly as missed cache hits, unstable hash-table behavior, or equality/hash mismatches in users rather than as standalone test failures here.
