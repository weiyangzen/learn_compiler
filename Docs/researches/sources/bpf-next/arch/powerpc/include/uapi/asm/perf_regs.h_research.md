# Research: sources/bpf-next/arch/powerpc/include/uapi/asm/perf_regs.h

Source group: `group-000817-97be437de666`
Grouped report: `Docs/researches/groups/group-000817-97be437de666_research.md`

## `sources/bpf-next/arch/powerpc/include/uapi/asm/perf_regs.h`
Purpose: enumerates PowerPC perf sample register indices and masks, including extended PMU SPR sets for newer ISA levels. Dependencies/integration: user/kernel perf ABI for register capture; risk/study note: the separate `PERF_REG_PMU_MASK_300` and `_31` document CPU-generation-dependent availability.
