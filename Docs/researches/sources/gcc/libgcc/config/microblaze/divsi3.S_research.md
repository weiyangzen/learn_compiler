# Research: sources/gcc/libgcc/config/microblaze/divsi3.S

## Purpose
This assembly file implements signed 32-bit division for MicroBlaze using a software long-division loop with explicit sign normalization.

## Important APIs/Data Structures
- The exported symbol is `__divsi3`.
- Register roles are documented in comments: dividend enters in `r5`, divisor in `r6`, and quotient returns in `r3`.
- Saved temporaries `r28` through `r31` hold sign, quotient/mod state, and loop bookkeeping across the routine.

## Control Flow
- The routine saves caller state, checks for divisor zero and zero dividend, and computes the sign of the result by XORing the original operands.
- It negates negative operands to operate on magnitudes, initializes quotient (`r3`), remainder (`r30`), and a 32-iteration counter (`r29`).
- A leading-bit search shifts the dividend until its top `1` is positioned for the main long-division loop, after which each iteration shifts the partial remainder, tries a subtraction against the divisor, and shifts the quotient accumulator.
- At loop end the code negates the quotient if needed, restores the saved registers, and returns; divide-by-zero and zero-dividend both currently return `0` through the shared exit path.

## Dependencies
- The file depends on MicroBlaze register conventions, delayed branches, and arithmetic instructions such as `ADDC`, `RSUB`, and `BGEI`.
- On Linux it also emits `.note.GNU-stack` metadata for stack executability control.

## Integration Points
- This is the libgcc helper GCC uses for signed integer division on MicroBlaze when a hardware divide instruction is unavailable or not selected.
- It shares algorithmic structure with the modulus helpers but exports the quotient-focused ABI symbol the compiler expects.

## Risks
- The divide-by-zero path returns zero rather than trapping, which is a target-policy choice but also a semantic hazard for code expecting a hardware exception or explicit failure path.
- The sign and leading-bit logic has to handle `0x80000000` carefully; the file contains a special branch for that case, indicating prior edge-condition awareness.

## Test/Build Signals
- Validation should cover positive/negative combinations, `INT_MIN`, and divide-by-zero behavior, not just ordinary quotients.
- Build signal includes successful assembly of the MicroBlaze delay-slot and section metadata syntax.
