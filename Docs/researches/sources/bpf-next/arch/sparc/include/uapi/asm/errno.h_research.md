# Research: sources/bpf-next/arch/sparc/include/uapi/asm/errno.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/errno.h`
Purpose: SPARC errno numbering, matching SunOS where possible. Important symbols: SPARC-specific values from `EINPROGRESS` onward plus aliases like `EWOULDBLOCK`, `EFSBADCRC`, and `EFSCORRUPTED`. Integration/risk/study: userspace ABI depends on exact numbering, especially for compatibility with Sun-derived software.
