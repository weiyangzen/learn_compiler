# Research: sources/bpf-next/arch/arm/include/uapi/asm/unistd.h

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/uapi/asm/unistd.h`
Purpose: ARM syscall-number UAPI selection and private ARM syscall definitions. Important symbols/config: `__NR_OABI_SYSCALL_BASE`, `__NR_SYSCALL_BASE`, EABI vs OABI include switch, `__NR_sync_file_range2`, and `__ARM_NR_*` private SWIs. Dependencies/integration: consumed by libc/syscall wrappers and mirrored by syscall-entry assembly. Risks/study: tightly coupled to generated `unistd-*.h` and `entry-common.S`; ABI-critical.
