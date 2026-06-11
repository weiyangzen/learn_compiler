# Research: sources/bpf-next/arch/arm/include/uapi/asm/signal.h

Source group: `group-000694-97f6ddbad20c`
Grouped report: `Docs/researches/groups/group-000694-97f6ddbad20c_research.md`

## `sources/bpf-next/arch/arm/include/uapi/asm/signal.h`
Purpose: ARM signal-number and signal-action UAPI. Important symbols/config: classic signal numbers, `SIGRTMIN/MAX`, ARM-specific flags like `SA_THIRTYTWO`/`SA_RESTORER`, `struct sigaction` for non-kernel consumers, `stack_t`. Dependencies/integration: userspace libc/kernel signal ABI. Risks/study: mixes legacy ARM semantics with generic signal defs; exact numbers and struct layout are ABI.
