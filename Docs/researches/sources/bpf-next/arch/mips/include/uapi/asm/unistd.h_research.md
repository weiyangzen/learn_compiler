# Research: sources/bpf-next/arch/mips/include/uapi/asm/unistd.h

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/unistd.h`
- Purpose: selects syscall number base and syscall table header by MIPS ABI.
- Important symbols: `__NR_Linux` values `4000`/`5000`/`6000`, inclusion of `unistd_o32.h`, `unistd_n64.h`, `unistd_n32.h`.
- Dependencies/integration: driven by `_MIPS_SIM`; this is the top-level syscall numbering ABI selector for userspace.
- Risks/study notes: syscall numbers differ per ABI even on one architecture; analysis of syscalls must always know the active `_MIPS_SIM`.
