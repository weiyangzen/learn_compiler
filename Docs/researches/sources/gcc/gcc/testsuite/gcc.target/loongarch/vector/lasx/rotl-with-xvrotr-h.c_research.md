# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/rotl-with-xvrotr-h.c

## Purpose
This wrapper validates LASX lowering of halfword rotate-left idioms to `xvrotr.h`.

## Important APIs/Data Structures
- Local source only defines `VLEN 32` and includes `../lsx/rotl-with-vrotr-h.c`.
- Assembly expectations enforce the intended rotate-right/negate lowering.

## Control Flow
- The included shared rotate testcase is compiled in a LASX 256-bit configuration.
- No runtime behavior exists; the check is entirely assembly-based.

## Dependencies
- Shared LSX rotate source not inspected here.
- `-O2 -mlasx -fno-vect-cost-model`.

## Integration Points
- Width-specific member of the rotate optimization test family.
- Tests pattern recognition for 16-bit vector lanes.

## Risks
- The actual rotate expressions live elsewhere, so this wrapper has limited standalone interpretability.
- Assembler count checks may need updates if equivalent instruction sequences become preferable.

## Test/Build Signals
- `scan-assembler-times "xvrotr\\.h" 2`.
- `scan-assembler-times "xvneg\\.h" 1`.
- Compile-only LASX backend test.
