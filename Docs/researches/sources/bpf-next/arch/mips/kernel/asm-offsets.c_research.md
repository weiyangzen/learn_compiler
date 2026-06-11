# Research: sources/bpf-next/arch/mips/kernel/asm-offsets.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/asm-offsets.c`
- Purpose: compile-time generator of structure offsets/constants for assembly code.
- Important symbols: many `output_*_defines()` functions covering `pt_regs`, `task_struct`, `thread_info`, `thread_struct`, FPU state, MM, `sigcontext`, signal numbers, Octeon COP2, hibernation, PM, KVM, CPS boot config.
- Dependencies/integration: uses `linux/kbuild.h` macros like `OFFSET`/`DEFINE`; emitted constants feed assembly files such as exception entry and boot vectors.
- Risks/study notes: any C structure layout change that is consumed by assembly must be reflected here; config guards mirror assembly consumers and are part of the ABI between C and asm.
