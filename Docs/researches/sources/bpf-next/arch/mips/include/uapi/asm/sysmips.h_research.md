# Research: sources/bpf-next/arch/mips/include/uapi/asm/sysmips.h

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/sysmips.h`
- Purpose: exposes `sysmips(2)` command numbers still supported by Linux/MIPS.
- Important symbols: `SETNAME`, `FLUSH_CACHE`, `MIPS_FIXADE`, `MIPS_RDNVRAM`, `MIPS_ATOMIC_SET`.
- Dependencies/integration: standalone UAPI constants used by the deprecated `sysmips` syscall.
- Risks/study notes: the comment is important: syscall is deprecated and only this limited command subset is supported.
