# Research: sources/bpf-next/tools/testing/selftests/arm64/abi/syscall-abi-asm.S

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/abi/syscall-abi-asm.S`
Purpose: assembly half of the syscall ABI test that loads randomized GPR/FPSIMD/SVE/SME state, performs a syscall, and stores post-syscall state. Important symbols are `do_syscall`, ZA/ZT helper macros (`_ldr_za`, `_str_za`, `_ldr_zt`, `_str_zt`), and the explicit save/restore sequences for GPRs, SIMD registers, predicates, FFR, ZA, ZT0, and SVCR. Integration role: low-level executor paired with `syscall-abi.c`; risks are hard-coded instruction encodings and tight dependence on global symbol layout defined in C. Study note: the code distinguishes plain FPSIMD, SVE, and streaming SME paths because syscall entry/exit rules differ across those modes.
