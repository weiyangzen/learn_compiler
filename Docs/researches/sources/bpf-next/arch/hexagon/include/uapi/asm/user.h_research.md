# Research: sources/bpf-next/arch/hexagon/include/uapi/asm/user.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/uapi/asm/user.h`
Purpose: ELF core-dump register layout for userspace tools. Key items: `struct user_regs_struct` lists GPRs, loop/address registers, mod registers, predicate bits, GP/UGP, PC/cause/badva, optional `cs0/cs1`, and padding to 48 words. Dependencies/integration: consumed by ptrace regset copyout and signal context. Risks/study: ordering intentionally differs from kernel `pt_regs`, so conversion code must remain exact.
