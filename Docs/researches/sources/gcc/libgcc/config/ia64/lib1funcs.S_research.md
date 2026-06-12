# Research: sources/gcc/libgcc/config/ia64/lib1funcs.S

## Purpose
Centralizes many IA-64 libgcc helper routines in one assembly template file, covering floating-point division, integer division/modulus, nonlocal-goto stack helpers, trampolines, and compatibility entry points selected by preprocessor defines.

## Important APIs/Data Structures
Important exported helpers include `__divxf3`, `__divdf3`, `__divsf3`, signed and unsigned divide/mod helpers, `__ia64_save_stack_nonlocal`, `__ia64_nonlocal_goto`, `__ia64_restore_stack_nonlocal`, `__ia64_trampoline`, and compatibility wrappers for quad-precision conversions.

## Control Flow
Each section is gated by an `L_*` macro. Arithmetic helpers implement reciprocal approximation plus Newton-Raphson refinement, then convert or extract the final quotient/remainder. Integer division/modulus stages operands through FP registers to exploit IA-64 hardware. The nonlocal-goto helpers save or restore stack and backing-store state, and the trampoline block emits the setup needed for nested function trampolines.

## Dependencies
Depends on the assembler preprocessor, IA-64 instruction set semantics, ELF calling conventions, and the wrapper files that select which blocks are instantiated.

## Integration Points
This is the execution core behind several tiny wrapper files in the same directory. GCC-generated code calls these helpers when the compiler cannot inline the operation on IA-64.

## Risks
The file is performance-tuned and highly architecture-specific, so small instruction-sequencing changes can affect correctness, exception behavior, or backing-store handling.

## Test/Build Signals
Build signals are the large set of conditional entry points and successful assembly under the IA-64 assembler. Runtime signals come from arithmetic correctness, divide-by-zero behavior, working nested functions, and valid nonlocal stack restoration.
