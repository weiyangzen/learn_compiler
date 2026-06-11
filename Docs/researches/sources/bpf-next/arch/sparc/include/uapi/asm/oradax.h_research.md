# Research: sources/bpf-next/arch/sparc/include/uapi/asm/oradax.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/oradax.h`
Purpose: Oracle DAX driver API for command submission/completion control blocks. Important symbols: `dax_command`, result structs/unions, mmap sizing constants, and `DAX_SUBMIT_*`/`DAX_CCB_*` enums. Integration/risk/study: comments say several enums must match hypervisor definitions, so drift would break userspace/kernel/HV interoperability.
