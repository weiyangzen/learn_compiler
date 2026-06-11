# Research: sources/bpf-next/arch/openrisc/include/uapi/asm/Kbuild

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/uapi/asm/Kbuild`
- Purpose: UAPI export rules for OpenRISC asm headers.
- Important symbols: exports generated syscall header `unistd_32.h`; marks `ucontext.h` generic.
- Dependencies/integration: used by kernel header installation tooling.
- Risks/study notes: syscall header naming confirms 32-bit userspace ABI surface.
