# Research: sources/bpf-next/arch/arm/mach-s3c/wakeup-mask.h

Source group: `group-000710-e1091b71e657`
Grouped report: `Docs/researches/groups/group-000710-e1091b71e657_research.md`

## `sources/bpf-next/arch/arm/mach-s3c/wakeup-mask.h`
- Purpose: defines `NO_WAKEUP_IRQ`, `struct samsung_wakeup_mask`, and the sync helper prototype.
- Dependencies/integration: shared between PM backend and wake-mask helper. Study note: include guard ends with `__file__`, not `__FILE__`; guard still works because it is just a macro name.
