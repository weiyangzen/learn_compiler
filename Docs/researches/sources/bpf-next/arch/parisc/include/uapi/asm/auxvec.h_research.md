# Research: sources/bpf-next/arch/parisc/include/uapi/asm/auxvec.h

Source group: `group-000802-bad7ead6a785`
Grouped report: `Docs/researches/groups/group-000802-bad7ead6a785_research.md`

## `sources/bpf-next/arch/parisc/include/uapi/asm/auxvec.h`
Purpose: defines PA-RISC aux vector constants.

Important symbols/configuration:
- `AT_SYSINFO_EHDR` is 33, documenting vDSO base entry.

Dependencies/integration:
- User ABI for ELF loader/runtime.

Risks/study notes:
- Direct ABI constant; must remain stable.
