# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/hwif.h

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/hwif.h`
Purpose: public callback interface layer for the driver, defining descriptor/DMA/MAC/PTP/mode/TC/MMC/EST/VLAN ops structs plus convenience macros that null-check callbacks. Important symbols are the ops types (`struct stmmac_desc_ops`, `struct stmmac_dma_ops`, `struct stmmac_ops`, etc.) and the `stmmac_do_callback` / `stmmac_do_void_callback` macro family used throughout the driver. It depends on Linux networking types and forward declarations from the STMMAC subsystem, and it is the compile-time contract that all hardware-specific files satisfy. Risks/study notes: the callback macros collapse missing functions to `-EINVAL`, so callers must distinguish “unsupported” from real failures; this header is effectively the driver’s internal vtable ABI.
