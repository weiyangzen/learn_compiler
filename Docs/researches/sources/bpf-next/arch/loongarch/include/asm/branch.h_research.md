# Research: sources/bpf-next/arch/loongarch/include/asm/branch.h

Source group: `group-000747-afc08743298a`
Grouped report: `Docs/researches/groups/group-000747-afc08743298a_research.md`

## `sources/bpf-next/arch/loongarch/include/asm/branch.h`
Minimal helper header for exception return PCs. `exception_era()` reads `regs->csr_era`, and `compute_return_era()` advances it by 4 bytes, reflecting fixed-width instruction size. Integration is exception/single-step logic; study note is that this assumes normal 4-byte instruction flow.
