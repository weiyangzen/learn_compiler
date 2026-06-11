# Research: sources/bpf-next/arch/arm/include/asm/user.h

Source group: `group-000693-c8ce0745b543`
Grouped report: `Docs/researches/groups/group-000693-c8ce0745b543_research.md`

## `sources/bpf-next/arch/arm/include/asm/user.h`
Purpose: userspace-visible core-dump/register/FP/VFP structures. Key symbols/config: `struct user_fp`, `struct user`, `struct user_vfp`, `struct user_vfp_exc`. Dependencies/integration: ptrace/core dump/signal ABI surface for debuggers. Risks/study notes: comments are explicit that layout supports GDB/core-file expectations, so these are stable ABI objects.
