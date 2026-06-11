# Research: sources/bpf-next/arch/x86/include/asm/shmparam.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/shmparam.h`
- Single constant header defining `SHMLBA` as `PAGE_SIZE`.
- Integration is SysV SHM attach alignment on x86. Study note: intentionally trivial, but user/kernel ABI visible.
