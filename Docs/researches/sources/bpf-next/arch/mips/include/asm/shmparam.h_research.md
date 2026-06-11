# Research: sources/bpf-next/arch/mips/include/asm/shmparam.h

Source group: `group-000782-28e18359cf15`
Grouped report: `Docs/researches/groups/group-000782-28e18359cf15_research.md`

## `sources/bpf-next/arch/mips/include/asm/shmparam.h`
- Purpose: MIPS shared-memory attach alignment policy.
- Key symbols: `__ARCH_FORCE_SHMLBA` and `SHMLBA` set to `0x40000`.
- Integration/risk: consumed by SysV SHM code; the forced alignment is architecture-specific and affects userspace attach addresses.
