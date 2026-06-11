# Research: sources/bpf-next/arch/sh/include/uapi/asm/auxvec.h

Source group: `group-000879-2584f21b3bdb`
Grouped report: `Docs/researches/groups/group-000879-2584f21b3bdb_research.md`

## `sources/bpf-next/arch/sh/include/uapi/asm/auxvec.h`
SH ELF auxiliary-vector additions: `AT_FPUCW`, `AT_SYSINFO_EHDR`, and three cache-shape entries, with `AT_VECTOR_SIZE_ARCH` set to 5. The cache-shape bit encoding is documented inline; userland ABI depends on these numeric assignments staying fixed.
