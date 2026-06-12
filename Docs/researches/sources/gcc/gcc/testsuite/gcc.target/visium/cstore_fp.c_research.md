# Research: sources/gcc/gcc/testsuite/gcc.target/visium/cstore_fp.c

## Purpose
This Visium test checks how boolean compare results are materialized for floating-point ordered comparisons with `-fno-trapping-math`. The target expectation is that condition-code transfers are implemented with `adc.l` and `subc.l` rather than with extra compare/set sequences.

## Important APIs/Data Structures
The file consists of small predicate-returning helpers ``. Each function returns the truth value of a single comparison directly as an `int`, which exposes the cstore lowering path with minimal noise.

## Control Flow
Each helper evaluates one comparison and immediately returns its boolean result. Because there are no additional computations or branches, the generated instruction mix directly reflects how the backend converts condition codes into integer 0/1 values.

## Dependencies
Dependencies are the Visium backend, the selected optimization flags, and the embedded DejaGnu directives `/* { dg-do compile } */`, `/* { dg-options "-O -fno-trapping-math" } */`, `/* { dg-final { scan-assembler-times "adc.l" 2 } } */`, `/* { dg-final { scan-assembler-times "subc.l" 2 } } */`.

## Integration Points
These files test the boundary between GCC's generic compare expansion and the Visium target's condition-code materialization patterns. The floating-point variant also checks that the chosen lowering is still valid when trapping math has been disabled.

## Risks
Instruction-count checks can be brittle when the backend changes how it normalizes booleans. Any future introduction of dedicated set-on-condition instructions, or different combine decisions, would alter the expected `adc.l`/`subc.l` counts.

## Test/Build Signals
Each file is compile-only and succeeds by matching exact mnemonic counts in the final assembly. The checks are: /* { dg-final { scan-assembler-times "adc.l" 2 } } */; /* { dg-final { scan-assembler-times "subc.l" 2 } } */.
