# Research: sources/bpf-next/drivers/scsi/stex.c

Source group: `group-003281-94c49fdd3b8f`
Grouped report: `Docs/researches/groups/group-003281-94c49fdd3b8f_research.md`

## `sources/bpf-next/drivers/scsi/stex.c`
Purpose: PCI SCSI low-level driver for Promise SuperTrak EX controllers, spanning several hardware families (`st_shasta`, `st_yosemite`, `st_yel`, `st_P3`) with distinct MMIO protocols, queue formats, and reset/handshake flows.

Important symbols/configuration: `struct st_hba` is the live adapter state; `struct st_ccb` tracks in-flight commands; `stex_card_info[]` binds hardware type to queue sizing and function pointers; `msi` module parameter toggles MSI except where forced for `st_P3`; `driver_template` wires SCSI midlayer hooks; `stex_pci_tbl[]` defines supported PCI IDs.

Dependencies/integration: tightly coupled to Linux PCI, DMA, workqueue, reboot notifier, and SCSI midlayer APIs. Integration is via `stex_probe()` allocating coherent DMA rings plus status/scratch/copy areas, then handshake, `scsi_add_host()`, and `scsi_scan_host()`. Interrupt handling splits between legacy MU (`stex_intr()`/`stex_mu_intr()`) and SS-style devices (`stex_ss_intr()`/`stex_ss_mu_intr()`).

Protocol/data-path notes: requests are built in `stex_queuecommand_lck()`, optionally short-circuiting several commands (`MODE_SENSE_10`, `INQUIRY`, `PASSTHRU_GET_DRVVER`). SG mapping differs between classic and SS controllers (`stex_map_sg()` vs `stex_ss_map_sg()`). Completion translates firmware SRB/SCSI status to Linux result codes in `stex_scsi_done()`.

Risks: heavy reliance on controller-specific magic offsets and doorbell semantics; lots of shared mutable queue indices under host lock; abort/reset paths can race with interrupts and workqueue-driven resets; hardcoded special-case command emulation means behavioral quirks are firmware-family-specific. `register_reboot_notifier()` is called in probe and unregistered in several teardown paths, so lifetime review matters.

Study notes: follow `stex_probe()` -> `stex_handshake()` -> `stex_queuecommand_lck()` -> `stex_*_send_cmd()` -> interrupt completion path. The reset story is central: `stex_do_reset()` dispatches to hardware-family-specific resets, flushes outstanding requests with `return_abnormal_state()`, then re-handshakes.
