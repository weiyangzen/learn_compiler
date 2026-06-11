# Research: sources/bpf-next/arch/sh/include/cpu-sh4/cpu/fpu.h

Source group: `group-000878-7d2721c32216`
Grouped report: `Docs/researches/groups/group-000878-7d2721c32216_research.md`

## `sources/bpf-next/arch/sh/include/cpu-sh4/cpu/fpu.h`
- Purpose/key symbols: SH-4 FPU `FPSCR` bit definitions for enables, double precision, rounding mode, and exception cause bits.
- Dependencies/integration/risks: Consumed by FPU emulation/save/restore or exception code. ABI/hardware correctness depends on these masks.
