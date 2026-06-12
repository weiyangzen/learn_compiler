# Research: sources/gcc/libgcc/config/mips/vr4120-div.S

## Purpose
This assembly file works around the VR4120 signed-division bug by implementing out-of-line signed divide and modulo helpers on top of unsigned division. It exists specifically for `-mfix-vr4120` builds.

## Important APIs/Data Structures
The exported routines are __vr4120_divsi3, __vr4120_modsi3. The local `DIV` macro, selected from DIV, normalizes signs, performs `divu`, and reapplies the correct sign to the quotient.

## Control Flow
Both helpers share the `DIV` macro. It computes the sign of the quotient from `x ^ y`, negates negative operands to avoid the faulty signed divide instruction, performs `divu`, traps on division by zero with `break 7`, and negates the result if needed. The modulo helper then multiplies the quotient back by the original divisor and subtracts from the original dividend.

## Dependencies
It includes `gnustack.h` and assumes VR4120-specific runtime selection by the compiler or build system.

## Integration Points
Compiler-generated calls for signed divide and modulo can be redirected to these helpers when the VR4120 erratum workaround is enabled.

## Risks
The file deliberately changes arithmetic strategy to avoid a CPU bug, so any sign-handling error produces wrong answers only on edge cases such as `INT_MIN`. The explicit `break` on division by zero is also a different failure mode than the silent-return style used by some other targets.

## Test/Build Signals
Successful assembly or compilation into the MIPS libgcc objects is the first signal. Runtime coverage should exercise the corresponding ABI path, such as startup sequencing, soft-float emulation, unwind through a signal frame, or helper calls emitted by the compiler.
