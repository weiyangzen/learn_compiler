# Research: sources/bpf-next/arch/s390/include/asm/cpcmd.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/cpcmd.h`
Purpose/role: declares the in-kernel interface for issuing z/VM CP commands. The user-facing API is `cpcmd()`, with `__cpcmd()` as the lower-level backend.

Dependencies/integration: used only in VM environments that support CP command execution. Study note: the contract explicitly allows truncating oversized textual responses and warns that non-real-storage response buffers may sleep.
