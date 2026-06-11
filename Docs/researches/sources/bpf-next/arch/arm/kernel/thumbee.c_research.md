# Research: sources/bpf-next/arch/arm/kernel/thumbee.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/kernel/thumbee.c`
Adds ThumbEE CPU-extension detection and per-thread save/restore of the ThumbEE handler base register. `teehbr_read()`, `teehbr_write()`, `thumbee_notifier()`, and `thumbee_init()` are the main symbols; initialization checks ARMv7 plus `CPUID_EXT_PFR0`, sets `HWCAP_THUMBEE`, and registers a thread notifier. Integration is small but architecture-specific: thread switches preserve `thread_info->thumbee_state`; risk is mostly hardware specificity and the absence of further validation beyond the feature register check.
