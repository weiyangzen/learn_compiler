# Research: sources/gcc/gcc/testsuite/gcc.target/i386/sse2-shiftqihi-constant-1.c

## Purpose
This compile-only regression test checks that GCC lowers `sse2-shiftqihi-constant-1.c` to the expected SSE2-oriented instruction sequence for the expressed operation. It is tagged for PR target/95524. The source is intentionally small so backend instruction selection or optimization regressions are easy to detect from the emitted assembly.

## Important APIs/Data Structures
- Key functions: `foo_ashiftrt_128`, `foo_ashift_128`, `foo_lshiftrt_128`.
- DejaGnu final checks scan for `scan-assembler-times "pand\[^\n\]*%xmm" 3`, `scan-assembler-times "psraw\[^\n\]*%xmm" 1`, `scan-assembler-times "pxor\[^\n\]*%xmm" 1`, `scan-assembler-times "psubb\[^\n\]*%xmm" 1`, which acts as the externally visible success contract for code generation.

## Control Flow
There is no runtime execution path. GCC only needs to parse and optimize the declared globals and helper functions, after which DejaGnu inspects the generated output for `scan-assembler-times "pand\[^\n\]*%xmm" 3`, `scan-assembler-times "psraw\[^\n\]*%xmm" 1`, `scan-assembler-times "pxor\[^\n\]*%xmm" 1`, `scan-assembler-times "psubb\[^\n\]*%xmm" 1`.

## Dependencies
- Primary codegen flags come from `dg-options`: `-O2 -msse2 -mno-avx`.

## Integration Points
- Its final pass/fail state also depends on DejaGnu pattern scans, so it integrates with backend assembly/tree-dump expectations rather than only runtime comparisons.

## Risks
- Assembler or dump-pattern matching is intentionally strict, which makes the test sensitive to harmless mnemonic spelling, scheduling, or pattern-selection changes in the backend.

## Test/Build Signals
- DejaGnu mode: `compile`.
- Build flags: `-O2 -msse2 -mno-avx`.
- Post-build checks: `scan-assembler-times "pand\[^\n\]*%xmm" 3`, `scan-assembler-times "psraw\[^\n\]*%xmm" 1`, `scan-assembler-times "pxor\[^\n\]*%xmm" 1`, `scan-assembler-times "psubb\[^\n\]*%xmm" 1`, `scan-assembler-times "psllw\[^\n\]*%xmm" 1`, `scan-assembler-times "psrlw\[^\n\]*%xmm" 1`.
