# Research: sources/gcc/libgcc/sync.c

## Purpose
Provides out-of-line libgcc wrappers for the legacy `__sync_*` atomic builtins on targets that need callable helpers instead of or in addition to inline instruction sequences.

## Important APIs/data structures
The file is driven by preprocessor parameters rather than by one fixed function body. Important macros are `DEFINE_V_PV`, `DEFINE_V_PVV`, `DEFINE_BOOL_PVV`, `DEFINE1`, and `DEFINE`, along with build-time selectors `FN`, `SIZE`, and `Lsync_synchronize`. Type aliases such as `UQItype`, `UHItype`, `USItype`, `UDItype`, and `UTItype` are chosen to match the requested operation size.

## Control flow
When `FN` is defined, the file instantiates exactly one wrapper family such as `__sync_fetch_and_add_4` or `__sync_bool_compare_and_swap_8`. Each generated wrapper is trivial: it forwards its arguments to the corresponding builtin name without the size suffix. When `FN` is not defined but `Lsync_synchronize` is, the file emits only the barrier helper `__sync_synchronize`. Size-specific code is gated by the `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_N` capability macros.

## Dependencies
Depends on the compiler recognizing the unsuffixed `__sync_*` identifiers inside the wrappers as builtins rather than recursively binding them to the just-defined external symbols. It also depends on build machinery supplying `FN`/`SIZE` or `Lsync_synchronize` and on the target defining the appropriate `__GCC_HAVE_SYNC_COMPARE_AND_SWAP_*` macros.

## Integration points
This file is compiled multiple times by the libgcc build when a target sets `SYNC` to `yes`. It bridges compiler-generated calls from restricted ISAs or modes, such as MIPS16-like environments, to the full atomic builtin implementations.

## Risks
The design is simple but fragile with respect to compiler builtin handling. If the inner `__sync_*` names are not treated as builtins, the generated wrappers would recurse. Type-size mismatches are also guarded only by compile-time array checks, so unusual targets that support an atomic width without the expected machine mode need explicit overrides.

## Test/build signals
The `sizeof(TYPE) == UNITS ? 1 : -1` arrays are direct build-time guards for the chosen mode mappings. The large comment block describing how the file is compiled once per routine is another strong signal that the real orchestration lives in libgcc make logic rather than in the file itself.
