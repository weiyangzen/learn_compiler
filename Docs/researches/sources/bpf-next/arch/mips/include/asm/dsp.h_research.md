# Research: sources/bpf-next/arch/mips/include/asm/dsp.h

Source group: `group-000772-1c7e2ee8a077`
Grouped report: `Docs/researches/groups/group-000772-1c7e2ee8a077_research.md`

## `sources/bpf-next/arch/mips/include/asm/dsp.h`
- Purpose: save/restore/init helpers for MIPS DSP ASE context in task switch and exception paths.
- Important symbols/config: `__init_dsp`, `init_dsp`, `save_dsp`, `restore_dsp`, `__get_dsp_regs`; uses `mfhi1/mtlo*` and `wrdsp/rddsp`.
- Dependencies/integration/risk: depends on CPU feature detection (`cpu_has_dsp`), hazards, and thread DSP storage layout. Integration is analogous to FPU context management. Risk is silent no-op on non-DSP CPUs, so callers must not assume registers were touched.
