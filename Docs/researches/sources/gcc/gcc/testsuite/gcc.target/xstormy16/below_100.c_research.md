# Research: sources/gcc/gcc/testsuite/gcc.target/xstormy16/below_100.c

## Purpose
- Checks that __BELOW100__ word accesses and branches use the specialized low-memory code shape.

## Important APIs/Data Structures
- Primary callable surface: `foo`, `bar`.

## Control Flow
- The file defines one small function whose expression should lower to a target-specific instruction sequence under the requested optimization level.
- There is little or no runtime behavior; the backend is judged mainly by the generated assembly pattern.

## Dependencies
- The file-local dg directives select the optimization level and usually pair the source with one or more scan-assembler expectations.
- The source depends only on builtin operators or target intrinsics expressed as GCC builtins.

## Integration Points
- This is a leaf code-generation probe inside gcc.target/xstormy16, typically guarding one instruction selection rule.
- Neighboring tests cover adjacent operations, so this file contributes one narrow oracle to the broader backend matrix.

## Risks
- scan-assembler tests can become sensitive to innocuous mnemonic or scheduling changes even when semantics stay correct.
- Because the source is minimal, it does not by itself prove the instruction is used correctly in larger control-flow contexts.

## Test/Build Signals
- /* { dg-do compile } */
- /* { dg-options "-O2" } */
- /* { dg-final { scan-assembler "bn " } } */
- /* { dg-final { scan-assembler "b\[np\] " } } */
- Local assembler expectation(s): `bn `, `b\[np\] `.
