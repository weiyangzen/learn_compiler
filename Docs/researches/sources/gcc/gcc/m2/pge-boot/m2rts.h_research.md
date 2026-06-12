# Research: sources/gcc/gcc/m2/pge-boot/m2rts.h

## Purpose
Provides a thin bootstrap-facing adapter around the Modula-2 runtime registration API so the same source can either register modules dynamically or skip registration when building the special `MC_M2` scaffolded bootstrap path.

## Important APIs/data structures
- Includes `GM2RTS.h`, which is the real runtime interface.
- Macro `M2RTS_RegisterModule_Cstr(MODNAME, LIBNAME, init, fini, dep)`:
  - Expands to nothing under `MC_M2`.
  - Otherwise forwards to `M2RTS_RegisterModule`, casting C strings to the expected pointer form.

## Control flow
- No runtime flow exists in this header.
- Compile-time `#ifdef MC_M2` selects whether registration is suppressed or forwarded.

## Dependencies
- Hard dependency on `GM2RTS.h`.
- Uses C++ casts in the non-`MC_M2` branch, so consumers are expected to compile in a C++-aware environment.

## Integration points
- Used by bootstrap/runtime sources that need to register module init/fini pairs with the Modula-2 runtime.
- Its comment explicitly ties the `MC_M2` case to a static scaffold initialized by `main`.

## Risks
- The no-op `MC_M2` branch changes initialization semantics substantially; incorrect build-mode selection would either double-register modules or omit registration entirely.
- The macro hides type conversions, so interface changes in `GM2RTS.h` could break callers indirectly.

## Test/build signals
- Build signal is mostly preprocessor correctness: bootstrap builds should compile with `MC_M2`, normal runtime builds without it.
- Link-time success depends on `GM2RTS.h` and `M2RTS_RegisterModule` staying ABI-compatible with this macro wrapper.
