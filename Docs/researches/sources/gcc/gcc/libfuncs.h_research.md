# Research: sources/gcc/gcc/libfuncs.h

## Purpose
`libfuncs.h` declares the target-dependent bookkeeping for implicit runtime library calls used during GCC code generation. It centralizes access to a small table of well-known helper functions and to a hash table that maps optab-related requests to generated `rtx` library call symbols.

## Important APIs and Data Structures
- `enum libfunc_index`: fixed indices for implicit helper slots such as `LTI_unwind_sjlj_register`, `LTI_unwind_sjlj_unregister`, and `LTI_synchronize`.
- `struct libfunc_entry`: hash-table payload describing an optab-related library function using logical `op`, `mode1`, `mode2`, and an `rtx libfunc`.
- `struct libfunc_hasher`: `ggc_ptr_hash` specialization declaring `hash` and `equal`.
- `struct target_libfuncs`: per-target state containing:
  - `x_libfunc_table[LTI_MAX]`
  - `hash_table<libfunc_hasher> *x_libfunc_hash`
- Global access points:
  - `default_target_libfuncs`
  - `this_target_libfuncs` when `SWITCHABLE_TARGET`
  - macro aliases such as `libfunc_table`, `unwind_sjlj_register_libfunc`, and `synchronize_libfunc`
- External API: `set_stack_check_libfunc(const char *)` declared as implemented in `explow.cc`.

## Control Flow
This header only defines storage layout and accessor macros. The intended control flow is that target initialization or optab expansion code populates `this_target_libfuncs`, and later expand/codegen phases read `libfunc_table` or query `x_libfunc_hash` to obtain the `rtx` symbol to call. With `SWITCHABLE_TARGET`, the active target state is indirect through `this_target_libfuncs`; otherwise it aliases the default singleton.

## Dependencies
- GCC GC/type-annotation machinery via `GTY`.
- RTL type `rtx`.
- GCC hash-table utilities via `ggc_ptr_hash` and `hash_table`.
- Broader optab/machine mode concepts are intentionally referred to abstractly to avoid dragging in more headers.

## Integration Points
- Used by code expansion and optab handling to materialize calls to runtime helpers.
- The macros provide shorthand used throughout GCC backends and expansion code, reducing direct field access.
- The switchable-target indirection allows multilib or retargetable builds to swap libfunc state.

## Risks
- The header encodes some concepts as plain `int` rather than stronger enums, so accidental mismatches in `op` or mode values are possible.
- Macro accessors are convenient but bypass type-safe encapsulation.
- Consumers must respect the target-switching model; caching `libfunc_table` contents across target changes would be unsafe in switchable-target builds.

## Test/Build Signals
- Build signals are mainly linkage and type-checking for the declared globals and `set_stack_check_libfunc`.
- Runtime confidence comes from backend expansion tests that verify correct helper symbol selection for exception handling, synchronization, and stack checking.
- Because the data is GTY-managed, garbage-collector annotation regressions would surface during GCC's GC verification or long compiler runs.
