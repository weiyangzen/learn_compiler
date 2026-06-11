# Research: sources/bpf-next/arch/arm/kernel/vmcore_info.c

Source group: `group-000696-1236501a94fe`
Grouped report: `Docs/researches/groups/group-000696-1236501a94fe_research.md`

## `sources/bpf-next/arch/arm/kernel/vmcore_info.c`
Adds ARM-specific vmcore metadata at crash time by emitting `VMCOREINFO_CONFIG(ARM_LPAE)` when `CONFIG_ARM_LPAE` is enabled. Its role is kdump introspection support; no other logic is present.
