# Research: sources/gcc/gcc/testsuite/gcc.target/loongarch/vector/lasx/rotl-with-xvrotr-d.c

## Purpose
This wrapper checks recognition of 64-bit element rotate-left idioms for LASX, expecting lowering through `xvrotr.d`.

## Important APIs/Data Structures
- Defines `VLEN 32`.
- Includes `../lsx/rotl-with-vrotr-d.c` for the shared rotate testcase body.

## Control Flow
- After preprocessing, the included body is compiled as a 256-bit LASX testcase due to `VLEN 32`.
- Assembly is then matched for rotate-right and negate instruction counts.

## Dependencies
- Shared LSX rotate source outside the provided list.
- LASX compile flags with vector cost model disabled.

## Integration Points
- Part of the family of rotate-pattern reuse tests spanning byte/half/word/doubleword element sizes.
- Validates backend combine logic for 64-bit lanes.

## Risks
- Wrapper-only source means behavior shifts whenever the shared included file changes.
- Pattern counts may be brittle if the backend learns alternate but still-correct implementations.

## Test/Build Signals
- `scan-assembler-times "xvrotr\\.d" 2`.
- `scan-assembler-times "xvneg\\.d" 1`.
- Compile-only LASX codegen test.
