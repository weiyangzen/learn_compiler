# Research: sources/bpf-next/tools/testing/selftests/arm64/abi/syscall-abi.c

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/abi/syscall-abi.c`
Purpose: drives syscall ABI validation across multiple syscalls and multiple SVE/SME vector lengths. Important symbols are the randomized register-state buffers (`gpr_in/out`, `fpr_in/out`, `z_in/out`, `p_in/out`, `ffr_in/out`, `za_in/out`, `zt_in/out`), setup/check function tables in `regset[]`, `do_test()`, and vector-length enumeration via `prctl(PR_SVE_SET_VL/PR_SME_SET_VL)`. Integration role: specifies the expected preservation/clobber rules and pairs with the assembly helper to verify them empirically. Study note: the test intentionally checks standard SVE and streaming SME modes separately because syscall transitions are supposed to zero or preserve different register subsets.
