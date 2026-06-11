# Research: sources/bpf-next/drivers/mmc/host/toshsd.c

Source group: `group-002327-d17ca3a8646d`
Grouped report: `Docs/researches/groups/group-002327-d17ca3a8646d_research.md`

## `sources/bpf-next/drivers/mmc/host/toshsd.c`
- Purpose: Toshiba PCI SD host controller driver using MMIO plus PCI config-space controls for clock, power, LED, and interrupts; request path is PIO with threaded data IRQ handling.
- Important symbols/config: `toshsd_init()`, `__toshsd_set_ios()`, `toshsd_request()`, `toshsd_irq()`/`toshsd_thread_irq()`, `toshsd_start_cmd()`/`toshsd_start_data()`; it exposes only 4-bit data and simple stop handling.
- Dependencies/integration: depends on `toshsd.h` register map, PCI resource/PM APIs, MMC core, and `sg_mapping_iter` for threaded PIO transfers; probe wires a single `request_threaded_irq`.
- Risks/study notes: no DMA path; `toshsd_thread_irq()` transfers `count >> 2` words and assumes block sizes effectively align to 4 bytes; `MMC_STOP_TRANSMISSION` is short-circuited in software with synthetic response content instead of normal hardware response flow; on non-timeout errors IRQ path reinitializes the controller aggressively.
