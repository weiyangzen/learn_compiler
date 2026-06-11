# Research: sources/bpf-next/drivers/scsi/myrs.c

Source group: `group-003247-23b8490f2a7e`
Grouped report: `Docs/researches/groups/group-003247-23b8490f2a7e_research.md`

## `sources/bpf-next/drivers/scsi/myrs.c`
Purpose: main Linux SCSI driver for newer DAC960 V2 “SCSI-based firmware interface” controllers. It handles PCI probe/remove, mailbox-based command submission, IRQ completion, controller monitoring, sysfs/raid-class exposure, and SCSI device discovery/configuration.

Important symbols/configuration: `myrs_qcmd` writes command mailboxes into the shared memory ring; `myrs_exec_cmd` wraps synchronous direct/monitor commands with a completion; `myrs_get_ctlr_info`, `myrs_get_ldev_info`, `myrs_get_pdev_info`, `myrs_get_event`, and `myrs_get_fwstatus` are the control-plane IOCTL helpers; `myrs_queuecommand` is the data-plane path that builds `SCSI_10` or `SCSI_255` mailbox formats, allocates DMA-backed sense/DCDB/SG buffers, tags normal requests as `rq->tag + 3`, and hands them to firmware; `myrs_monitor` polls firmware health/event state and refreshes logical-device state; `myrs_sdev_*` and `myrs_shost_*` implement sysfs and SCSI device lifecycle; `DAC960_{GEM,BA,LP}_*` blocks provide family-specific MMIO doorbell/interrupt logic.

Dependencies/integration role: depends on the Linux PCI, DMA, workqueue, SCSI midlayer, and `raid_class` APIs, plus the V2 ABI in `myrs.h`. The overall lifecycle is `myrs_probe` -> `myrs_detect`/hardware init -> `myrs_get_config` -> mailbox/mempool setup -> `scsi_add_host`/`scsi_scan_host`; completions come back through family-specific IRQ handlers into `myrs_handle_cmdblk` or `myrs_handle_scsi`.

Visible risks: `disable_enclosure_messages_store` is registered as a host attribute but casts `dev` with `to_scsi_device`, which does not match the attribute context; `myrs_cleanup` calls `cs->disable_intr(cs)` even though the function pointer expects an MMIO base, not the HBA pointer; `myrs_translate_pdev` and `myrs_get_event` do not reset/populate command tag/control fields the way other direct commands do, so they appear to depend on prior mailbox contents; `myrs_log_event` calls `sdev_printk` before checking whether `scsi_device_lookup` returned `NULL`; `myrs_mode_sense` writes a 32-bit block-length field starting at offset 5 of an 8-byte block descriptor, which visibly overlaps the following mode-page data.

Study notes: the critical execution path is submit-ring/interrupt-ring symmetry. Trace `myrs_queuecommand` with `union myrs_cmd_mbox` in `myrs.h`, then compare it to `DAC960_*_intr_handler`; after that, read `myrs_monitor` to understand how asynchronous firmware state is surfaced into sysfs and raid-class status.
