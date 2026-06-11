# Research: sources/bpf-next/drivers/mmc/host/atmel-mci.c

Source group: `group-002316-5aae1656cb99`
Grouped report: `Docs/researches/groups/group-002316-5aae1656cb99_research.md`

## `sources/bpf-next/drivers/mmc/host/atmel-mci.c`
- Purpose: full-featured Atmel/AT91 MCI/HSMCI host driver supporting multiple slots, PIO/PDC/DMA transfer backends, SDIO IRQs, debugfs, runtime PM, and a workqueue-driven request state machine.
- Important symbols/config: large register/bitfield block defines the controller ABI; `struct atmel_mci` holds shared controller state, `struct atmel_mci_slot` per-slot state, and `struct atmel_mci_caps` selects behavior by IP version. FSM states are `STATE_*`, event bits are `EVENT_*`.
- Dependencies: MMC core, DMAengine, Atmel PDC (`linux/atmel_pdc.h`), GPIO descriptors for detect/WP, DT child nodes for slot config, debugfs, runtime PM, workqueues/timers, and clock/pinctrl APIs.
- Integration role: `atmci_probe()` maps registers, enables clock, discovers capabilities/version, chooses transfer backend (`prepare_data`/`submit_data`/`stop_transfer` function pointers), creates one `mmc_host` per slot, and shares a single controller queue across slots. The IRQ handler only snapshots status and sets event bits; `atmci_work_func()` performs serialized state transitions and request completion.
- Transfer architecture: PIO handles odd/small transfers; PDC backend uses double-buffered peripheral DMA registers; DMAengine backend programs slave SG descriptors and waits for `NOTBUSY` even after reads on affected hardware. `set_ios()` also arbitrates controller clock across multiple active slots.
- Risks/study notes: concurrency is central here; comments document locking/ordering guarantees and barrier requirements between IRQ and bottom-half work. Many version-specific quirks are encoded in `atmci_get_cap()`, including bad data ordering, reset requirements, non-4-byte block restrictions, and broken NOTBUSY semantics. Good file to study for Linux MMC host FSM design.
