# Research: sources/bpf-next/arch/hexagon/include/uapi/asm/Kbuild

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/uapi/asm/Kbuild`
Purpose: UAPI export list. Key items: exports `unistd_32.h` as syscall header and marks `ucontext.h` generic. Integration: drives generated userspace header installation. Risks/study: userspace ABI depends on these mappings.
