# Research: sources/bpf-next/arch/mips/include/asm/fpu_emulator.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/fpu_emulator.h`
- Purpose: declarations and stats plumbing for software FP emulation.
- Important symbols/config: per-CPU `mips_fpu_emulator_stats` under `CONFIG_DEBUG_FS`, `MIPS_FPU_EMU_INC_STATS`, `fpu_emulator_cop1Handler`, signal helpers, `process_fpemu_return`, and `mask_fcr31_x()`.
- Dependencies/integration/risk: depends on delay-slot emulation, instruction decode, task/thread structures. Integration is trap-time FP emulation and debug accounting. Risk is large stats surface and the special FCSR masking semantics; unimplemented exception is always treated as enabled.
