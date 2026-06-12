# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/autovec/strided/strided_ld_st-1-u16.c

## Purpose
This compile-only test instantiates the shared strided loop for `uint16_t` and checks that GCC RVV autovectorization recognizes it as a strided load/store pattern.

## Important APIs/Data Structures
The only local API is the macro instantiation `DEF_STRIDED_LD_ST_FORM_1(uint16_t)`, which emits `vec_strided_load_store_uint16_t_form_1`. The important data model is a pair of restricted pointers plus a runtime `stride` and `size`.

## Control Flow
The generated function is a single counted copy loop with sparse indexing on both input and output. No runtime harness is present here; the control-flow interest is entirely in how the vectorizer rewrites the loop.

## Dependencies
The file includes the local generator header `strided_ld_st.h` and relies on DejaGNU compile options to request RV64GCV code generation, optimized-tree dumps, and relaxed vector alignment.

## Integration Points
It is the compile-time counterpart to the matching `strided_ld_st-run-1-*` runtime wrapper. Together they separate semantic validation from opcode-selection regression checks.

## Risks
These tests are intentionally brittle against code-generation changes: small differences in `-O2` versus `-O3`, in vector-bit settings, or in store combining can change the expected count of optimized-tree markers or `vlse`/`vsse` opcodes.

## Test/Build Signals
The main signals are `dg-do compile`, `-march=rv64gcv -mabi=lp64d -mno-vector-strict-align -fno-vect-cost-model -fdump-tree-optimized`, `assembler vlse16.v x1`, `assembler vsse16.v x1`, `optimized dump .MASK_LEN_STRIDED_LOAD  x2`, `optimized dump .MASK_LEN_STRIDED_STORE  x2`, `optimized dump .MASK_LEN_STRIDED_LOAD  x1`, `optimized dump .MASK_LEN_STRIDED_STORE  x1`. Those checks are the entire reason this file exists.
