# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/rvv/xandesvector/policy/non-overloaded/nds_vfpmadb.c

## Purpose
This file validates Andes packed FP16 multiply-accumulate style intrinsics for `nds.vfpmadb.vf`. It covers unmasked, masked, mask-undisturbed, tail-undisturbed, and explicit-rounding variants across the available LMULs so the backend can be checked against a broad policy matrix.

## Important APIs/Data Structures
Important APIs are the Andes vector intrinsics declared by `andes_vector.h`, especially __riscv_nds_vfpmadb_vf_f16m1_mu, __riscv_nds_vfpmadb_vf_f16m1_rm_mu, __riscv_nds_vfpmadb_vf_f16m1_rm_tu, __riscv_nds_vfpmadb_vf_f16m1_rm_tum, __riscv_nds_vfpmadb_vf_f16m1_rm_tumu, __riscv_nds_vfpmadb_vf_f16m1_tu, __riscv_nds_vfpmadb_vf_f16m1_tum, __riscv_nds_vfpmadb_vf_f16m1_tumu, __riscv_nds_vfpmadb_vf_f16m2_mu, __riscv_nds_vfpmadb_vf_f16m2_rm_mu, and 38 more. The file uses non-overloaded API form, where the intrinsic name spells out the operand and result types. Local data structures are just RVV vector and mask typedefs such as `vfloat16m*`, `vbfloat16m*`, `vint8m*`, `vuint8m*`, and `vbool*` that encode the LMUL/mask pairing under test.

## Control Flow
The control flow is deliberately trivial: each test function forwards its arguments directly to one Andes intrinsic and returns the result when applicable. Coverage comes from breadth rather than branching, with 48 intrinsic call sites spanning policy suffixes like `tu`, `tum`, `tumu`, `mu`, and explicit `_rm_` forms where present.

## Dependencies
The source depends on `andes_vector.h` for intrinsic declarations and on DejaGNU target options to select the needed Andes extension in `-march`. It also depends on GCC RVV type support so the chosen vector/mask typedef pairs resolve correctly for both RV32 and RV64 options when those variants are present.

## Integration Points
Its integration point is the RISC-V backend code generator: the file verifies that front-end intrinsic calls, policy suffix handling, and vector type selection all converge on the intended vendor opcode plus a correctly parameterized `vsetvli`/`vsetivli` sequence.

## Risks
The main regression risks are policy-bit mismatches, wrong overloaded resolution, and accidental fallback to a generic RVV instruction or helper sequence instead of the vendor opcode. These files are compile-only, so they cannot detect runtime semantic bugs if the assembler pattern still matches.

## Test/Build Signals
The file is a `dg-do compile` test. Build signals come from target-specific `-march`/`-mabi` options and from a final assembler scan that counts the expected mnemonic exactly once per wrapper family expansion. Relevant directives: /* { dg-options "-march=rv32gv_zvfh_xandesvpackfph -O3 -mabi=ilp32" { target { rv32 } } } */; /* { dg-options "-march=rv64gv_zvfh_xandesvpackfph -O3 -mabi=lp64d" { target { rv64 } } } */; /* { dg-final { scan-assembler-times {vseti?vli\s+[a-z0-9]+,\s*[a-z0-9]+,\s*e[0-9]+,\s*mf?[1248],\s*t[au],\s*m[au]\s+nds\.vfpmadb\.vf\s+} 48 } } */.

