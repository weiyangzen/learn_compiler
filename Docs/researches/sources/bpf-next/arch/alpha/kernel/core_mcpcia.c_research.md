# Research: sources/bpf-next/arch/alpha/kernel/core_mcpcia.c

Source group: `group-000677-60ec0ffad3b1`
Grouped report: `Docs/researches/groups/group-000677-60ec0ffad3b1_research.md`

## `sources/bpf-next/arch/alpha/kernel/core_mcpcia.c`
- Purpose: implements MCPCIA multi-hose probing, sparse config-space access, DMA window setup, and machine-check/error reporting.
- Dependencies/integration/risk/study notes: depends on MCPCIA register macros, per-CPU machine-check bookkeeping, SMP, and generic PCI hose allocation. The design intentionally probes absent hoses via faulting reads, so correctness depends on subtle `mcheck_expected/taken/extra` coordination.
