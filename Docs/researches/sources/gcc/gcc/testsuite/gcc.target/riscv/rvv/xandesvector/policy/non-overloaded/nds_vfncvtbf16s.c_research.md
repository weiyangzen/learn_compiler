# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/xandesvector/policy/non-overloaded/nds_vfncvtbf16s.c

## Purpose
This file checks Andes BF16 narrowing conversion intrinsics from `vfloat32*` to `vbfloat16*` across several LMULs, including forms with explicit rounding mode arguments. It verifies that GCC lowers each wrapper to `nds.vfncvt.bf16.s` and pairs it with matching vector configuration code.

## Important APIs/Data Structures
Important APIs are the Andes vector intrinsics declared by `andes_vector.h`, especially __riscv_nds_vfncvt_bf16_s_bf16m1_rm_tu, __riscv_nds_vfncvt_bf16_s_bf16m1_tu, __riscv_nds_vfncvt_bf16_s_bf16m2_rm_tu, __riscv_nds_vfncvt_bf16_s_bf16m2_tu, __riscv_nds_vfncvt_bf16_s_bf16m4_rm_tu, __riscv_nds_vfncvt_bf16_s_bf16m4_tu, __riscv_nds_vfncvt_bf16_s_bf16mf2_rm_tu, __riscv_nds_vfncvt_bf16_s_bf16mf2_tu, __riscv_nds_vfncvt_bf16_s_bf16mf4_rm_tu, __riscv_nds_vfncvt_bf16_s_bf16mf4_tu. The file uses non-overloaded API form, where the intrinsic name spells out the operand and result types. Local data structures are just RVV vector and mask typedefs such as `vfloat16m*`, `vbfloat16m*`, `vint8m*`, `vuint8m*`, and `vbool*` that encode the LMUL/mask pairing under test.

## Control Flow
The control flow is deliberately trivial: each test function forwards its arguments directly to one Andes intrinsic and returns the result when applicable. Coverage comes from breadth rather than branching, with 10 intrinsic call sites spanning policy suffixes like `tu`, `tum`, `tumu`, `mu`, and explicit `_rm_` forms where present.

## Dependencies
The source depends on `andes_vector.h` for intrinsic declarations and on DejaGNU target options to select the needed Andes extension in `-march`. It also depends on GCC RVV type support so the chosen vector/mask typedef pairs resolve correctly for both RV32 and RV64 options when those variants are present.

## Integration Points
Its integration point is the RISC-V backend code generator: the file verifies that front-end intrinsic calls, policy suffix handling, and vector type selection all converge on the intended vendor opcode plus a correctly parameterized `vsetvli`/`vsetivli` sequence.

## Risks
The main regression risks are policy-bit mismatches, wrong overloaded resolution, and accidental fallback to a generic RVV instruction or helper sequence instead of the vendor opcode. These files are compile-only, so they cannot detect runtime semantic bugs if the assembler pattern still matches.

## Test/Build Signals
The file is a `dg-do compile` test. Build signals come from target-specific `-march`/`-mabi` options and from a final assembler scan that counts the expected mnemonic exactly once per wrapper family expansion. Relevant directives: /* { dg-options "-march=rv32gv_xandesvbfhcvt -mabi=ilp32 -O3 -fno-schedule-insns -fno-schedule-insns2" { target { rv32 } } } */; /* { dg-options "-march=rv64gv_xandesvbfhcvt -mabi=lp64d -O3 -fno-schedule-insns -fno-schedule-insns2" { target { rv64 } } } */; /* { dg-final { scan-assembler-times {vseti?vli\s+[a-z0-9]+,\s*a0,\s*e[0-9]+,\s*mf?[1248],\s*t[au],\s*m[au]\s+nds\.vfncvt\.bf16\.s[ivxfswum.]*\s+} 10 } } */.

