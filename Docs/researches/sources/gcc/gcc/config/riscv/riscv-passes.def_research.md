# Research: sources/gcc/gcc/config/riscv/riscv-passes.def

## Purpose
This file declares where RISC-V-specific RTL passes are inserted into GCC’s target pass pipeline. It is the scheduling map for target-local optimizations and transforms.

## Important APIs/Data Structures
- Pass insertion directives:
  - `INSERT_PASS_AFTER (pass_combine, 1, pass_bclr_lowest_set_bit);`
  - `INSERT_PASS_AFTER (pass_rtl_store_motion, 1, pass_shorten_memrefs);`
  - `INSERT_PASS_AFTER (pass_split_all_insns, 1, pass_avlprop);`
  - `INSERT_PASS_BEFORE (pass_fast_rtl_dce, 1, pass_vsetvl);`
  - `INSERT_PASS_BEFORE (pass_shorten_branches, 1, pass_insert_landing_pad);`
  - `INSERT_PASS_BEFORE (pass_shorten_branches, 1, pass_combine_popretz);`
  - `INSERT_PASS_AFTER (pass_cse2, 1, pass_vector_permconst);`

## Control Flow
There is no runtime control flow in the file itself. The pass manager consumes these directives to build the execution order. The main semantic content is relative placement: for example, `pass_combine_popretz` runs late, just before branch shortening, and `pass_shorten_memrefs` runs after RTL store motion.

## Dependencies
The file depends on the named passes existing in the generic pass manager and on the RISC-V pass constructors being exported through `riscv-protos.h` and implemented in target source files.

## Integration Points
- Hooks target-local passes into the global GCC optimization pipeline.
- Encodes ordering constraints that other RISC-V files rely on, especially `riscv-opt-popretz.cc`.

## Risks
Pass placement is often as important as pass logic. Moving a pass can invalidate assumptions about canonical RTL shape, available analysis, or subsequent cleanups. This file therefore carries hidden dependencies even though it is only seven lines long.

## Test/Build Signals
There are no direct tests. Problems surface as missed optimizations, malformed RTL due to running too early or too late, or build failures if a referenced pass name disappears.
