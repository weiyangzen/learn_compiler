# Research: sources/gcc/gcc/config/or1k/or1k-protos.h

## Purpose
This header is the OR1K backend's public prototype surface for machine-description expanders and helper routines implemented in `or1k.cc`. It gives the `.md` patterns and other target glue a stable declaration point for frame layout, call lowering, comparison expansion, and atomic operation emission.

## Important APIs/data structures
- `or1k_initial_elimination_offset`, `or1k_initial_frame_addr`, `or1k_dynamic_chain_addr`, `or1k_return_addr`: frame and unwind helpers used by target macros in `or1k.h`.
- `or1k_expand_prologue`, `or1k_expand_epilogue`, `or1k_profile_hook`, `or1k_expand_eh_return`: statement-level emitters for function entry/exit, profiling, and exception return support.
- `or1k_expand_move`, `or1k_expand_compare`, `or1k_expand_call`: core expander entry points for move, compare, and call patterns.
- Atomic expander family under `#ifdef RTX_CODE`: compare-and-swap, exchange, and read-modify-write routines for both word and subword cases.

## Control flow
The file itself has no executable logic. Its control-flow role is indirect: `or1k.h` binds target macros to these functions, machine descriptions reference them by name, and `or1k.cc` supplies the implementations. The `RTX_CODE` guard keeps RTL-specific declarations unavailable in contexts that parse the header without full RTL types.

## Dependencies
- Depends on GCC target types such as `HOST_WIDE_INT`, `rtx`, `machine_mode`, and `rtx_code`.
- Couples directly to implementation in `sources/gcc/gcc/config/or1k/or1k.cc`.
- Is consumed by OR1K target headers and machine-description generated code rather than by front-end code.

## Integration points
- `or1k.h` uses the frame-related functions through target macros like `INITIAL_ELIMINATION_OFFSET`, `INITIAL_FRAME_ADDRESS_RTX`, and `RETURN_ADDR_RTX`.
- Atomic prototypes correspond to expander names used by OR1K atomic instruction patterns.
- The move/compare/call expanders are the bridge between generic GCC RTL expansion and OR1K-specific instruction formation.

## Risks
- Because this is a declaration-only surface, drift between prototypes here and definitions in `or1k.cc` would break compilation or, worse, silently mis-type ABI-sensitive helpers.
- The `RTX_CODE` guard means call sites must include the header in the right compilation mode; moving declarations across the guard can break non-RTL users.

## Test/build signals
- Primary build signal is successful compilation of the OR1K backend and generated insn output that references these symbols.
- Failures would usually appear as missing prototype warnings, type mismatches, or unresolved references when building `or1k.cc` and the OR1K machine description.
