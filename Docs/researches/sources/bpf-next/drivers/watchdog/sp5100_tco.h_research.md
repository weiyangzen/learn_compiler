# Research: sources/bpf-next/drivers/watchdog/sp5100_tco.h

Source group: `group-003517-1eadd5425a7b`
Grouped report: `Docs/researches/groups/group-003517-1eadd5425a7b_research.md`

## `sources/bpf-next/drivers/watchdog/sp5100_tco.h`
Hardware definition header for `sp5100_tco.c`, collecting register offsets, bit masks, hardcoded PM I/O ports, PCI config offsets, ACPI MMIO offsets, and layout-specific constants for SP5100/SB800/embedded FCH variants. It defines the MMIO view (`SP5100_WDT_CONTROL`, `SP5100_WDT_COUNT`), control bits like `START_STOP`, `FIRED`, `ACTION_RESET`, and the PM-side decode/disable/second-resolution fields the C file mutates. Study value is high because almost all chipset branching in the driver is encoded here; the main risk is semantic coupling between opaque vendor constants and multiple access paths without additional abstraction.
