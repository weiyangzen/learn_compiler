# Research: sources/gcc/gcc/testsuite/gcc.dg/vmx/debug-1.c

## Purpose
- Preserves debug information for several VMX-related representations by taking addresses of a vector object, a typedef'd array, a struct, and a union that all contain vector-like data.
- The source is aimed at debugger visibility and type emission, not vector computation.

## Important APIs and Data Structures
- The important data structures are global `vector unsigned char v`, typedef `T` as a 16-byte array, struct `R`, and union `U` exposing multiple scalar views of the same 16-byte storage.
- `use(void *p)` is an intentionally empty sink that keeps each address-taking expression live.

## Control Flow
- `main()` passes the addresses of `v`, `t`, `r`, and `u` to `use()` and returns `0`.
- There is no branching; the test exists so the compiler must emit sensible debug info for each object kind.

## Dependencies
- Includes `<altivec.h>` for VMX or VSX vector types and builtin interfaces.

## Integration Points
- This file integrates with DWARF or stabs generation for VMX vector types and adjacent aggregates.
- It complements `debug-2.c` through `debug-4.c`, which introduce initialized values and arithmetic states for debugger inspection.

## Risks
- No runtime assertions verify the produced debug metadata; usefulness depends on external debugger-based inspection or testsuite comparisons.
- Because `use()` is empty, very aggressive optimization could alter how much state remains observable if debug settings are not controlled.

## Test and Build Signals
- Successful compilation and clean program exit are the only in-file signals.
