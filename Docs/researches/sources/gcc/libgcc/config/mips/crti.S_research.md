# Research: sources/gcc/libgcc/config/mips/crti.S

## Purpose
This file contributes the prologue fragments for the MIPS `.init` and `.fini` sections. It creates the stack frame and saves the return address that later startup fragments expect.

## Important APIs/Data Structures
It defines `_init` and `_fini` in executable sections and uses either 32-bit or 64-bit stack frame layouts depending on `__mips64`.

## Control Flow
There is no branching in the main path. Each section entry subtracts stack space and saves the return address register, leaving the rest of the `.init` or `.fini` chain to subsequent linked fragments.

## Dependencies
The file includes `gnustack.h` for stack-note policy and assumes the linker concatenates `.init` and `.fini` fragments in the normal crt order.

## Integration Points
This object is the opening half of the crt pair with `crtn.S`. Compiler-generated constructor and destructor plumbing, plus libc startup code, rely on these exact entry labels and frame shapes.

## Risks
Any mismatch with `crtn.S` breaks section unwinding or return flow. The code also hardcodes spill offsets, so ABI or alignment drift would be a low-level runtime failure.

## Test/Build Signals
Successful assembly or compilation into the MIPS libgcc objects is the first signal. Runtime coverage should exercise the corresponding ABI path, such as startup sequencing, soft-float emulation, unwind through a signal frame, or helper calls emitted by the compiler.
