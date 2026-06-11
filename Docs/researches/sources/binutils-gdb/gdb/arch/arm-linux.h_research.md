# Research: sources/binutils-gdb/gdb/arch/arm-linux.h

Source group: `group-000280-956bd340a992`
Grouped report: `Docs/researches/groups/group-000280-956bd340a992_research.md`

## `sources/binutils-gdb/gdb/arch/arm-linux.h`
- Purpose: ARM Linux ABI/layout constants and declarations for Linux-specific stepping helpers.
- Important symbols: `ARM_CPSR_GREGNUM`, signal/ucontext offsets, `ARM_NEW_SIGFRAME_MAGIC`, declarations for `arm_linux_sigreturn_next_pc_offset` and `arm_linux_get_next_pcs_fixup`.
- Dependencies/integration: documents old/new RT and non-RT signal-frame layouts used by `arm-linux.c`.
- Risks: constants are tightly tied to kernel/glibc ABI expectations; wrong offsets break sigreturn unwinding/stepping.
- Study notes: comments are valuable here because they explain why stack-layout detection is partly inferential.
