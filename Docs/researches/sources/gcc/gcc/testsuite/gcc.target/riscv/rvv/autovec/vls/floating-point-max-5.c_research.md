# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/floating-point-max-5.c

## Purpose
This file is a GCC DejaGNU `compile`-time RVV VLS test that checks floating max recognition from compare-selects or builtins. It lives in the fixed-length autovectorization suite, so it instantiates the same source shape across many explicit vector sizes and then checks whether the RISC-V vector backend emits the intended instruction sequence under `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2 -mrvv-max-lmul=m8 -ffast-math`.

## Important APIs/Data Structures
`DEF_CALL_VV`: Defines a loop that applies a builtin call elementwise to two vector inputs. Important scalar element types: float, double. The test relies on `__builtin_fmaxf` and `__builtin_fmax` rather than open-coded comparisons.

## Control Flow
The file expands 21 macro instantiations across fixed lengths 1..1024 (11 fixed lengths). Each instantiation becomes a tiny single-loop kernel, so the control flow is intentionally trivial and dominated by the elementwise expression encoded by `DEF_CALL_VV`. This file uses builtin calls rather than compare-select loops, so it checks front-end builtin folding into the same RVV max instruction family.

## Dependencies
Direct source dependency: `def.h`, which supplies the vector typedefs and generator macros used by this file. Build/test harness dependency: GCC DejaGNU directives (`dg-do`, `dg-options`, `dg-final`) drive how the file is compiled and what artifacts are checked. Target dependency: `rv64gcv_zvfh_zvl4096b` enables RVV features required by the expected instructions. LMUL dependency: `m8` allows the suite to cover the largest fixed-length instances in this file. Math-mode dependency: `-ffast-math` relaxes IEEE constraints so compare-select or fused forms can collapse to RVV FP min/max/FMA instructions.

## Integration Points
The file integrates with the GCC vectorizer by presenting small canonical loops or vector expressions whose shape should be recognized by tree/RTL passes. It integrates with backend verification by scanning the final assembler for `vfmax\.vv\s+v[0-9]+,\s*v[0-9]+,\s*v[0-9]+` exactly 19 time(s). It also guards against undesirable lowering artifacts: `csrr`.

## Risks
This is a compile-only test, so it does not validate runtime numerical correctness, exception behavior, or ABI interactions after code generation. Assembler count checks are sensitive to backend canonicalization changes; a semantically equivalent instruction sequence can still fail the test if mnemonic shape changes. The permissive math flags used here mean the coverage is intentionally narrower than strict IEEE compilation modes.

## Test/Build Signals
Compilation mode: `compile`. Build flags: `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2 -mrvv-max-lmul=m8 -ffast-math`. Assembler positives: `vfmax\.vv\s+v[0-9]+,\s*v[0-9]+,\s*v[0-9]+` x19. Assembler negatives: `csrr`.
