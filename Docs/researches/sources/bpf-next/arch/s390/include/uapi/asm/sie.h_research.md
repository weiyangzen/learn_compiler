# Research: sources/bpf-next/arch/s390/include/uapi/asm/sie.h

Source group: `group-000866-c9761095e10f`
Grouped report: `Docs/researches/groups/group-000866-c9761095e10f_research.md`

## `sources/bpf-next/arch/s390/include/uapi/asm/sie.h`
Pure decode/trace-support header exporting symbolic tables and macros for diagnose codes, SIGP orders, program interruption codes, intercept instruction decoding, and SIE intercept codes. Its role is tooling/observability rather than runtime control, and the macro-based decoder is intentionally parser-friendly.
