## `sources/bpf-next/drivers/scsi/myrb.h`
Purpose: ABI/header for the older DAC960 V1 firmware path. It defines controller limits, firmware opcodes/status codes, packed mailbox formats, enquiry/configuration reply layouts, per-controller state (`struct myrb_hba`), and MMIO register maps for LA/PG/PD families.

Important symbols/configuration: `enum myrb_cmd_opcode` is the command surface; `MYRB_STATUS_*` values are firmware return codes reused across multiple command classes; `union myrb_cmd_mbox` encodes the 13-byte-on-wire mailbox variants (`type3`, `type4`, `type5`, `typeX`); `struct myrb_enquiry`, `myrb_enquiry2`, `myrb_ldev_info`, `myrb_pdev_state`, `myrb_config2`, and `myrb_dcdb` are firmware-facing DMA payloads; `struct myrb_hba` carries mailbox rings, DMA pools, controller capabilities, monitor flags, and hardware-specific function pointers.

Dependencies/integration role: tightly coupled to Linux PCI/SCSI primitives (`struct pci_dev`, `Scsi_Host`, workqueues, completions, DMA pools, spinlocks, mutexes) and to the controller firmware’s exact byte layout. It is the contract that a V1 implementation file would use to marshal commands, consume status mailboxes, and interpret controller metadata.

Risks: the file relies heavily on packed enums, packed structs, and C bitfields for on-wire/MMIO ABI, which is brittle across endianness/compiler assumptions; many status codes intentionally alias the same numeric value, so callers must interpret them in command context; V1 DMA address fields inside request payloads are mostly `u32`, so any implementation must preserve the controller’s apparent 32-bit DMA expectations.

Study notes: read this as a hardware protocol map, not normal business logic. The most important flow is `myrb_cmdblk` -> `union myrb_cmd_mbox` -> DMA/status mailbox ring in `struct myrb_hba`, then the LA/PG/PD register offsets/doorbells that move those mailboxes to firmware.

## `sources/bpf-next/drivers/scsi/myrs.c`
Purpose: main Linux SCSI driver for newer DAC960 V2 “SCSI-based firmware interface” controllers. It handles PCI probe/remove, mailbox-based command submission, IRQ completion, controller monitoring, sysfs/raid-class exposure, and SCSI device discovery/configuration.

Important symbols/configuration: `myrs_qcmd` writes command mailboxes into the shared memory ring; `myrs_exec_cmd` wraps synchronous direct/monitor commands with a completion; `myrs_get_ctlr_info`, `myrs_get_ldev_info`, `myrs_get_pdev_info`, `myrs_get_event`, and `myrs_get_fwstatus` are the control-plane IOCTL helpers; `myrs_queuecommand` is the data-plane path that builds `SCSI_10` or `SCSI_255` mailbox formats, allocates DMA-backed sense/DCDB/SG buffers, tags normal requests as `rq->tag + 3`, and hands them to firmware; `myrs_monitor` polls firmware health/event state and refreshes logical-device state; `myrs_sdev_*` and `myrs_shost_*` implement sysfs and SCSI device lifecycle; `DAC960_{GEM,BA,LP}_*` blocks provide family-specific MMIO doorbell/interrupt logic.

Dependencies/integration role: depends on the Linux PCI, DMA, workqueue, SCSI midlayer, and `raid_class` APIs, plus the V2 ABI in `myrs.h`. The overall lifecycle is `myrs_probe` -> `myrs_detect`/hardware init -> `myrs_get_config` -> mailbox/mempool setup -> `scsi_add_host`/`scsi_scan_host`; completions come back through family-specific IRQ handlers into `myrs_handle_cmdblk` or `myrs_handle_scsi`.

Visible risks: `disable_enclosure_messages_store` is registered as a host attribute but casts `dev` with `to_scsi_device`, which does not match the attribute context; `myrs_cleanup` calls `cs->disable_intr(cs)` even though the function pointer expects an MMIO base, not the HBA pointer; `myrs_translate_pdev` and `myrs_get_event` do not reset/populate command tag/control fields the way other direct commands do, so they appear to depend on prior mailbox contents; `myrs_log_event` calls `sdev_printk` before checking whether `scsi_device_lookup` returned `NULL`; `myrs_mode_sense` writes a 32-bit block-length field starting at offset 5 of an 8-byte block descriptor, which visibly overlaps the following mode-page data.

Study notes: the critical execution path is submit-ring/interrupt-ring symmetry. Trace `myrs_queuecommand` with `union myrs_cmd_mbox` in `myrs.h`, then compare it to `DAC960_*_intr_handler`; after that, read `myrs_monitor` to understand how asynchronous firmware state is surfaced into sysfs and raid-class status.

## `sources/bpf-next/drivers/scsi/myrs.h`
Purpose: firmware ABI/header for the newer DAC960 V2 SCSI-interface driver. It defines opcodes, IOCTLs, controller/device info payloads, event/health buffers, command/status mailbox layouts, the HBA runtime state, and MMIO register maps for GEM/BA/LP families.

Important symbols/configuration: `enum myrs_cmd_opcode` and `enum myrs_ioctl_opcode` define the controller command surface; `struct myrs_ctlr_info`, `myrs_ldev_info`, `myrs_pdev_info`, `myrs_fwstat`, and `myrs_event` are the major DMA reply formats; `struct myrs_cmd_ctrl`, `myrs_cmd_tmo`, `myrs_pdev`, `myrs_ldev`, `union myrs_sgl`, and especially `union myrs_cmd_mbox` define the 64-byte command mailbox ABI used by `myrs.c`; `struct myrs_cmdblk` is the in-kernel submission/completion wrapper; `struct myrs_hba` stores mailbox rings, DMA pools, monitor state, controller info/event buffers, and hardware hooks.

Dependencies/integration role: this header is the shared protocol contract between `myrs.c`, Linux kernel subsystems, and controller firmware. It bridges SCSI requests into mailbox formats and hardware interrupts back into Linux completions/results.

Risks: like `myrb.h`, this file uses packed structs and bitfields extensively, so binary layout correctness is critical; register constants and mailbox field sizes are hardware-facing and must not drift; `MYRS_IOCTL_UNPAUS_EDEVICE` looks like a typo in the enum name, which is harmless if used consistently but is easy to misuse in later code.

Study notes: start with `union myrs_cmd_mbox`, because nearly all driver behavior is field-filling into one of its variants. Then map those mailbox fields to `struct myrs_hba` ring pointers and the GEM/BA/LP register definitions at the bottom of the file.
