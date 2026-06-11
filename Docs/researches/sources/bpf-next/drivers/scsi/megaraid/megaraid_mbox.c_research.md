# Research: sources/bpf-next/drivers/scsi/megaraid/megaraid_mbox.c

Source group: `group-003231-21f78ff8cfb6`
Grouped report: `Docs/researches/groups/group-003231-21f78ff8cfb6_research.md`

## `sources/bpf-next/drivers/scsi/megaraid/megaraid_mbox.c`
- Purpose: mailbox-based MegaRAID low-level driver. It probes PCI HBAs, initializes firmware mailbox transport, translates SCSI commands into mailbox/passthrough requests, handles interrupts/completions, exposes sysfs attributes, and integrates with the common management module.
- Important symbols/config: module params `unconf_disks`, `busy_wait`, `max_sectors`, `cmd_per_lun`, `fast_load`, `debug_level`; PCI match table `pci_id_table_g`; SCSI host template `megaraid_template_g`; init/probe/remove/shutdown path; mailbox issuance helpers (`mbox_post_cmd`, `mbox_post_sync_cmd`, `megaraid_busywait_mbox`); command builder `megaraid_mbox_build_cmd`; ISR/DPC pair `megaraid_isr` and `megaraid_mbox_dpc`; management entrypoints `megaraid_mbox_mm_handler` and sysfs LD-map fetch path.
- Dependencies: mailbox protocol/types from `megaraid_mbox.h`, common adapter/SCB machinery, PCI/DMA APIs, SCSI mid-layer, tasklets, wait queues/timers, sysfs attributes, and exported management-module symbols.
- Integration role: this is the concrete transport implementation for `CONFIG_MEGARAID_MAILBOX`. It consumes the common adapter model from `mega_common.h`, registers itself with the SCSI core, and delegates user-management command multiplexing to `megaraid_mm.c`.
- Risks: heavy reliance on old mailbox polling/doorbell sequencing and magic status values makes timeout behavior delicate; completion and reset paths coordinate multiple lists plus tasklet context, so ordering bugs would be hard to debug; `wait_till_fw_empty` manipulates `adapter->quiescent` as a counter while most code treats it as boolean; synchronous firmware commands and sysfs management paths share controller resources and can stall on firmware nonresponse.
- Study notes: trace the main data path in this order: `megaraid_probe_one` -> `megaraid_init_mbox` -> `megaraid_queue_command_lck` -> `megaraid_mbox_build_cmd` -> `mbox_post_cmd` -> `megaraid_ack_sequence` -> `megaraid_mbox_dpc`. For management traffic, trace `megaraid_cmm_register` -> `megaraid_mbox_mm_handler`.
