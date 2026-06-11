# Research: sources/bpf-next/arch/arm/mach-pxa/pxa-regs.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/pxa-regs.h`
Purpose: low-level register access/mapping primitives for PXA. Key symbols/config: `UNCACHED_PHYS_0` reservation, `io_v2p()`, `io_p2v()`, and register macros `__REG`, `__REG2`, `__PREG`. Dependencies/integration: almost every register header in this subset builds on these macros. Risks/study notes: `io_p2v()`/`io_v2p()` encode the legacy fixed MMIO mapping scheme; indexed access must use `__REG2` to avoid double translation.
