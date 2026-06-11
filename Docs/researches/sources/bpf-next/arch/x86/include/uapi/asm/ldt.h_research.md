# Research: sources/bpf-next/arch/x86/include/uapi/asm/ldt.h

Source group: `group-000920-1f4df089b6db`
Grouped report: `Docs/researches/groups/group-000920-1f4df089b6db_research.md`

## `sources/bpf-next/arch/x86/include/uapi/asm/ldt.h`
Purpose: UAPI for `modify_ldt` and x86 LDT entry description. Important symbols: `LDT_ENTRIES`, `LDT_ENTRY_SIZE`, `struct user_desc`, `MODIFY_LDT_CONTENTS_*`. Dependencies/integration: used by libc, Wine/DOSEMU, old TLS setups, and compat workloads. Risks/study notes: 64-bit comment warns that many fields are ignored or restricted; `lm` handling for 32-bit-origin descriptors is a compatibility trap.
