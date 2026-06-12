# Research: sources/gcc/libgcc/config/visium/set_trampoline_parity.c

## Purpose
This wrapper builds the Visium trampoline-parity helper from the shared `lib2funcs.c` implementation.

## Important APIs/Data Structures
The target API is `__set_trampoline_parity`, selected by defining `L_set_trampoline_parity` before including `lib2funcs.c`. The actual helper also relies on the internal `parity_bit` routine and on libgcc word-size types defined in the included source.

## Control Flow
There is no standalone runtime logic here. The wrapper exists only so the libgcc build can emit the trampoline-parity routine as its own translation unit.

## Dependencies
It depends fully on `sources/gcc/libgcc/config/visium/lib2funcs.c`, including that file's headers and word-size configuration logic. The wrapper contains no direct includes of its own.

## Integration Points
This symbol is used by Visium trampoline support to set a parity bit in each trampoline word. The wrapper is the build-system hook that isolates that helper from the other arithmetic routines in `lib2funcs.c`.

## Risks
The behavior is opaque unless the reader follows the include into `lib2funcs.c`, so maintenance mistakes can happen if someone edits one wrapper but forgets the shared source. Trampoline correctness is security- and execution-sensitive, so hidden coupling is the main risk.

## Test/Build Signals
The file's structure is the signal: it defines `L_set_trampoline_parity` and nothing else. Useful validation comes from trampoline-generation tests that confirm parity bits are applied as expected.
