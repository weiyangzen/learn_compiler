# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/vls/neg-2.c

## Purpose
Compile-only RVV arithmetic or logic autovectorization test over fixed VLS vector types and lengths.

## Important APIs/Data Structures
- Macro entry points: DEF_OP_V.
- Scalar type coverage visible in this file: _Float16, float, double.
- Fixed VLS lengths instantiated here: 2, 4, 8, 16, 32, 64, 128, 256, 512, 1024, 2048.

## Control Flow
- The file has no hand-written runtime algorithm; its primary flow is compile-time generation through 30 macro instantiations.
- Validation ends with DejaGnu `dg-final` checks, notably assembler-times {vfneg\.v\s+v[0-9]+,\s*v[0-9]+} x30; assembler-not {csrr}.

## Dependencies
- Source-level dependencies: def.h.
- Compile options hard-code the target contract: `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2 -mrvv-max-lmul=m8 -fdump-tree-optimized`.
- The file depends on GCC's DejaGnu testsuite harness understanding `dg-do`, `dg-options`, scan directives, and any helper directives such as `check-function-bodies`.

## Integration Points
- It integrates with the RISC-V RVV VLS autovectorization tests by instantiating fixed-length variants and asserting specific assembly or optimizer-dump outcomes.
- The repeated `scan-assembler-not {csrr}` rule ties the file to RVV paths that should not require dynamic CSR reads for these fixed-length cases.

## Risks
- The test is architecture- and option-sensitive: changes to RVV ISA strings, ABI, LMUL limits, or optimization flags can invalidate the expected output without any source-level semantic change.
- Most behavior is hidden behind macro expansion, so this file alone does not show the final helper bodies or exact vector typedef usage that GCC sees after preprocessing.

## Test/Build Signals
- `dg-do compile` makes this a compile-only test; there is no runtime or linker validation in the file itself.
- Primary build signal: `-march=rv64gcv_zvfh_zvl4096b -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2 -mrvv-max-lmul=m8 -fdump-tree-optimized`.
- Key post-build checks: vfneg\.v\s+v[0-9]+,\s*v[0-9]+ x30; csrr.
- The optimizer dump requirement means the file is also asserting that vectorization leaves out fallback scalar patterns, commonly via repeated `scan-tree-dump-not` markers like `N,N`.
