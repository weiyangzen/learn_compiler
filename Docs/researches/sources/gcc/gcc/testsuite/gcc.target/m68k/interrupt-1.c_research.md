# Research: sources/gcc/gcc/testsuite/gcc.target/m68k/interrupt-1.c

## Purpose
This file checks call and sibling-call behavior for normal and interrupt functions on m68k. It ensures GCC respects interrupt calling conventions when choosing jump versus call forms.

## Important APIs/Data Structures
The file declares `normal_sibcall`, `interrupt_call`, and `interrupt_sibcall`, with the last one marked `__attribute__((interrupt))`. It defines `normal`, `interrupt`, and `interrupt_2`, where the latter two also carry the interrupt attribute.

## Control Flow
Each function is a one-call wrapper. `normal` calls a normal sibling-call target, `interrupt` calls a normal interrupt-safe callee, and `interrupt_2` calls another interrupt function.

## Dependencies
The file depends on the m68k backend's interrupt attribute support and on DejaGNU assembly scanning. It is compiled with `-O2`.

## Integration Points
This test exercises call expansion and sibcall decisions in the presence of special interrupt ABIs. It is important because sibling-call optimization can be unsafe if the callee and caller do not share compatible epilogue requirements.

## Risks
The scan patterns assume particular jump or jsr forms in the emitted assembly. Backend refactors that preserve correctness but change mnemonic choice may require test updates.

## Test/Build Signals
The file is compile-only. Assembly must show a jump to `interrupt_sibcall`, a call to `interrupt_call`, and a jump to `normal_sibcall` matching the provided regexes.
