# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_main.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_main.c`
Purpose: top-level PF PCI driver for Cavium CNN55XX NITROX; owns probe/remove, firmware load, device list, readiness state, and PF HW/SW init. Important symbols: `nitrox_pci_tbl`, module param `qlen`, firmware paths `SE_FW`/`AE_FW`, `struct ucode`, `nitrox_load_fw()`, `nitrox_probe()`, `nitrox_remove()`, global `ndevlist`/`num_devices`. Dependencies: PCI core, firmware API, CSR helpers (`nitrox_read_csr`/`nitrox_write_csr`), HAL config helpers, ISR/debugfs/crypto registration, SR-IOV configure hook. Integration role: establishes BAR mapping, queue count, interrupts, firmware-on-core assignment, then exposes device via `nitrox_get_first_device()` to crypto frontends. Risks/study notes: firmware header is trusted after only size check; `nitrox_add_to_devlist()` return value is ignored in probe; removal refuses teardown if refcount is nonzero, which can strand resources; `shutdown()` is much lighter than `remove()` and skips driver-private cleanup.
