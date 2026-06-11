# Research: sources/bpf-next/arch/hexagon/include/uapi/asm/sigcontext.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/uapi/asm/sigcontext.h`
Purpose: userspace signal context layout. Key items: `struct sigcontext` contains `user_regs_struct` and is 8-byte aligned. Dependencies/integration: used by signal frame construction and libc unwinding. Risks/study: comments require append-only extension discipline.
