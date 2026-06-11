# Research: sources/bpf-next/arch/arm/mach-footbridge/common.c

Source group: `group-000698-d21abe143720`
Grouped report: `Docs/researches/groups/group-000698-d21abe143720_research.md`

## `sources/bpf-next/arch/arm/mach-footbridge/common.c`
- Purpose: shared FootBridge runtime for IRQ dispatch, early memory clock parsing, IO mapping, and reboot.
- Important symbols: `dc21285_get_irq()`, `dc21285_handle_irq()`, exported `mem_fclk_21285`, `footbridge_init_irq()`, `footbridge_map_io()`, `footbridge_restart()`.
- Dependencies/integration/risk: depends on raw CSR register macros from `dec21285.h`, ISA IRQ chaining, ATAG/early param parsing, and board machine-type checks; direct MMIO dereferences and watchdog-reset sequencing are hardware-specific and nonportable.
