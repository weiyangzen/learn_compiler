# Research: sources/bpf-next/arch/powerpc/include/asm/crashdump-ppc64.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/crashdump-ppc64.h`
Purpose: defines the backed-up low-memory source region used by PPC64 crash/purgatory trampoline code. It documents strict assumptions shared with assembly.
Key symbols/config: `BACKUP_SRC_START`, `BACKUP_SRC_END`, `BACKUP_SRC_SIZE`.
Integration/risk/study: ABI with `arch/powerpc/purgatory/trampoline_64.S`; comments explicitly warn about width and alignment assumptions.
