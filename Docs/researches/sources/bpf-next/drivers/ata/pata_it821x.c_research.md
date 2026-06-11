# Research: sources/bpf-next/drivers/ata/pata_it821x.c

Source group: `group-001047-30b1b86f58f1`
Grouped report: `Docs/researches/groups/group-001047-30b1b86f58f1_research.md`

## `sources/bpf-next/drivers/ata/pata_it821x.c`
Substantial driver for ITE IT8211/IT8212 and RDC D1010, handling both normal passthrough IDE mode and controller-managed “smart” RAID mode with firmware-visible quirks.

- Important symbols: `struct it821x_dev` caches clock mode, per-device desired clock priority, and timing words; `it821x_port_start()` allocates this state, detects smart mode from config byte `0x50`, and probes firmware info via custom command `0xFA`.
- Passthrough path: `it821x_passthru_set_piomode()` and `_set_dmamode()` populate cached timing words; `it821x_clock_strategy()` flips per-channel 50/66 MHz source based on device needs; `bmdma_start/stop` temporarily swap PIO/MWDMA timings because registers are shared.
- Smart mode path: `it821x_smart_qc_issue()` whitelists a small command subset; `it821x_smart_set_mode()` refuses normal tuning and trusts firmware-selected DMA/PIO; `it821x_dev_config()` and `it821x_read_id()` patch identify data, cap `max_sectors` at 255, and mark firmware-managed quirks.
- Integration role: `it821x_init_one()` chooses passthrough, smart, or RDC-specific ops; module parameter `noraid` can force IT8212 into bypass mode by rewriting several PCI config registers in `it821x_disable_raid()`.
- Risks/study notes: this file mixes real ATA devices and pseudo-RAID volumes; identify data is intentionally modified; timing is revision-sensitive (`timing10` erratum); ATAPI DMA is broadly restricted.
