# Research: sources/bpf-next/drivers/mmc/host/wbsd.c

Source group: `group-002328-ca76f3eb83f1`
Grouped report: `Docs/researches/groups/group-002328-ca76f3eb83f1_research.md`

## `sources/bpf-next/drivers/mmc/host/wbsd.c`
- Purpose: Winbond W83L51xD SD/MMC host driver for legacy Super-I/O hardware. It supports both PnP discovery and manual resource selection, and can transfer data via ISA DMA or a buggy FIFO path.
- Important symbols/configuration: module parameters `param_nopnp`, `param_io`, `param_irq`, and `param_dma` control probing/resources. The driver uses config-port unlock sequences plus `valid_ids[] = { 0x7112 }` to discover hardware. Runtime state lives in `struct wbsd_host` from `wbsd.h`.
- Request/data path: `wbsd_request()` validates card presence and rejects unsupported data opcodes, then prepares data with `wbsd_prepare_data()`, sends the command with `wbsd_send_command()`, and finishes data asynchronously through bottom-half work. FIFO transfers use `wbsd_fill_fifo()`/`wbsd_empty_fifo()`; DMA transfers copy SG data into a single ISA-safe bounce buffer.
- Interrupt/work design: hard IRQ handler `wbsd_irq()` only latches ISR bits and schedules work items. Card detection, FIFO servicing, CRC handling, timeout handling, and request completion all run in workqueue context, which is necessary given the controller’s unreliable FIFO/interrupt behavior.
- Dependencies/integration role: ties the MMC core to legacy x86-style I/O ports, ISA DMA, platform or PnP device models, and Super-I/O configuration space. `wbsd_init()` handles host allocation, chip scan/configuration, resource reservation, initialization, and `mmc_add_host()`.
- Risks/study notes: this driver documents severe silicon bugs up front, and the code reflects that with polling loops, workqueue hacks, and fallback logic. FIFO size reporting is known broken, FIFO threshold IRQs are unreliable, and APIC systems may lose empty interrupts. `wbsd_prepare_data()` has strict 64 KiB DMA assumptions and uses `BUG_ON()` for invariant violations. The data-command whitelist in `wbsd_request()` is important: unsupported opcodes with attached data are rejected because the hardware only recognizes a fixed command subset as “data commands.”
