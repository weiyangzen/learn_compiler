# Research: sources/gcc/libgcc/config/microblaze/muldi3_hard.S

## Purpose
This file implements 64-bit multiplication for MicroBlaze systems with hardware multiply support by decomposing both operands into 16-bit chunks and accumulating the needed partial products.

## Important APIs/Data Structures
- The exported symbol is `muldi3_hardproc`.
- Operands arrive as `r5:r6` and `r7:r8`; the result returns in `r3:r4`.
- Registers `r20` through `r27` hold the 16-bit slices `A` through `H` described in the file comment, while stack slots temporarily hold intermediate 32-bit and 16-bit partial results.

## Control Flow
- The prologue stores the original operands on the stack and saves callee-saved registers used during the computation.
- It extracts eight 16-bit chunks from the two 64-bit operands, computes the low `D*H` product first, and then accumulates successive diagonals such as `C*H + D*G`, `B*H + C*G + D*F`, and `A*H + B*G + C*F + D*E`.
- Intermediate carries and halfword splits are staged through stack memory so the routine can reconstruct the final high and low 32-bit result words correctly.
- After moving the result into `r3:r4`, it restores saved registers and returns.

## Dependencies
- The implementation depends on the presence of the hardware `mul` instruction and on MicroBlaze halfword load/store instructions such as `lhui` and `shi`.
- Linux builds again carry `.note.GNU-stack` metadata.

## Integration Points
- This is the hard-multiply specialized libgcc path for 64-bit integer multiplication on MicroBlaze.
- It complements the simpler 32-bit multiply helper and avoids a slower purely shift-add algorithm when the core has hardware multiply support.

## Risks
- The routine is register- and stack-layout heavy, making it easy to introduce carry-propagation mistakes during maintenance.
- The algorithm only keeps the low 64 bits of the mathematical product, so callers must already be aligned with normal two's-complement truncation semantics.

## Test/Build Signals
- Validation should include cross-checks against a reference 64-bit multiply across random values and sign patterns.
- Successful assembly is also meaningful because the routine exercises a large subset of MicroBlaze load/store and multiply syntax.
