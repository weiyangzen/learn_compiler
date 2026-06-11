# Research: sources/bpf-next/tools/testing/selftests/arm64/fp/fp-ptrace-asm.S

Source group: `group-004574-ac75d57671a8`
Grouped report: `Docs/researches/groups/group-004574-ac75d57671a8_research.md`

## `sources/bpf-next/tools/testing/selftests/arm64/fp/fp-ptrace-asm.S`
- Purpose: assembly half of the ptrace FP/SVE/SME test; loads child register state from globals, stops for parent inspection/modification, then stores resulting state back.
- Important symbols: exported `load_and_save`; feature flags in `x0`; uses globals like `v_in/out`, `z_in/out`, `p_in/out`, `ffr_in/out`, `za_in/out`, `zt_in/out`, `fpmr_in/out`, `svcr_in/out`, `sve_vl_out`, `sme_vl_out`.
- Dependencies: `fp-ptrace.h` feature-bit definitions and `sme-inst.h` raw SME/FPMR/ZA/ZT macros; relies on `brk #0` synchronization with parent ptracer.
- Integration role: precise register exerciser for `fp-ptrace.c`, avoiding compiler/libc interference in advanced architectural state handling.
- Risks/study notes: restore epilogue looks suspicious: `ldp x11, x12, [sp, #-0x10]` should usually post-increment from `[sp], #0x10`; this is worth checking against surrounding stack discipline. Logic carefully distinguishes SVE vs streaming SVE, FA64-gated FFR, ZA enablement, and ZT availability.
