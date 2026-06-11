# Research: sources/bpf-next/arch/sparc/include/uapi/asm/fcntl.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/fcntl.h`
Purpose: SPARC-specific open/fcntl flag definitions. Important symbols: arch values for `O_*`, `F_*`, `F_RDLCK`/`F_WRLCK`/`F_UNLCK`, and the `O_SYNC`/`O_DSYNC` compatibility scheme. Integration/risk/study: the `O_SYNC` comment explains a deliberate ABI trick; `O_NDELAY` differs between 32-bit and 64-bit builds.
