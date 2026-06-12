# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/synthesis-1.c

## Purpose
This file is a large RV64 constant-synthesis sweep. It defines 2,016 tiny leaf functions, each returning one compile-time `unsigned long` literal, and treats the aggregate assembler instruction count as the contract. The constants are mostly sparse positive masks built from a few set bits spread across the 64-bit word, so the test stresses the RISC-V backend's ability to materialize many related immediates efficiently with bitmanip and shift-add forms.

## Important APIs/Data Structures
The only C-level API surface is the repeated `unsigned long foo_<hex>(void)` pattern. The effective "data set" is the function matrix itself: each function name encodes the literal it returns. The important harness structures are the DejaGnu directives `dg-do compile`, `dg-require-effective-target rv64`, `dg-skip-if`, `dg-options "-march=rv64gcb"`, and the final `scan-assembler-times` regex over `add|addi|bseti|li|ret|sh1add|sh2add|sh3add|slli`.

## Control Flow
There is no dynamic control flow. Every function is a single basic block that returns a constant. The test's real control flow lives in the testsuite harness: compile for RV64 with `rv64gcb`, skip optimization modes other than the intended one, then count matching instructions in the emitted assembler. The expected total is `5822`, so the whole file behaves as one aggregated backend regression signal rather than 2,016 separate assertions.

## Dependencies
This test depends on GCC's RISC-V backend, DejaGnu's compile-and-scan machinery, RV64 target support, and the `B` extension pieces implied by `rv64gcb`. It also depends on `-O1`-style optimization behavior because the skip directives exclude `-O0`, `-Og`, `-O2`, `-O3`, `-Os`, `-Oz`, and `-flto`.

## Integration Points
The file integrates with the `gcc.target/riscv` testsuite as a backend code-generation benchmark. Changes in immediate synthesis, instruction combining, dead-code elimination, or instruction selection for `bseti`/`sh*add`/`slli` can change the final count. It is especially sensitive to how the RISC-V expander chooses between generic `li` and more structured bit-building sequences.

## Risks
Because the assertion is an aggregate instruction count, the test is coarse-grained: one regression can be masked by an unrelated improvement elsewhere in the file. It also bakes in a performance heuristic, not just correctness, so legitimate backend retuning may require count updates. The file is intentionally optimization-sensitive, which is why it aggressively skips other optimization levels.

## Test/Build Signals
Build mode is compile-only. Target gating excludes `riscv_abi_e` and requires `rv64`. The active ISA string is `-march=rv64gcb`. The decisive signal is a single assembler regex count of `5822` matching instructions, with `ret` included so even function epilogues participate in the expected total.
