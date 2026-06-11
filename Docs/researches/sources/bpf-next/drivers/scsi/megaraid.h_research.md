# Research: sources/bpf-next/drivers/scsi/megaraid.h

Source group: `group-003231-21f78ff8cfb6`
Grouped report: `Docs/researches/groups/group-003231-21f78ff8cfb6_research.md`

## `sources/bpf-next/drivers/scsi/megaraid.h`
- Purpose: legacy MegaRAID mailbox-driver header for `drivers/scsi/megaraid.c` style code. It defines firmware mailbox layouts, passthrough packets, ioctl ABI, RAID inquiry/config structures, controller soft state, and internal function prototypes.
- Important symbols/config: feature toggles like `MEGA_HAVE_CLUSTERING`, `MEGA_HAVE_ENH_PROC`, queue sizing (`MAX_COMMANDS`, `DEF_CMD_PER_LUN`, `MAX_SGLIST`), on-wire mailbox structs `mbox_t`/`mbox64_t`, passthrough structs `mega_passthru` and `mega_ext_passthru`, per-command `scb_t`, adapter state `adapter_t`, ioctl packets `uioctl_t` and `nitioctl_t`, and many firmware opcodes such as `MEGA_MBOXCMD_*`, `FC_NEW_CONFIG`, `FC_DEL_LOGDRV`, `MEGA_CLUSTER_CMD`.
- Dependencies: Linux SCSI core (`struct scsi_cmnd`, `Scsi_Host`), PCI/MMIO/port I/O, DMA mapping, procfs, synchronization (`spinlock_t`, `mutex`, `completion`, atomics), plus user ABI details via `__user` pointers and `BITS_PER_LONG`.
- Integration role: this file is the contract layer between the kernel driver, MegaRAID firmware mailbox protocol, proc/ioctl user interfaces, and the mid-layer SCSI queue/reset hooks declared at the end.
- Risks: extensive `__attribute__((packed))` and bitfields make layout/compiler assumptions critical; duplicated protocol constants vs the newer `drivers/scsi/megaraid/*` subtree can drift; ioctl structs embed raw userspace pointers with 32/64-bit conditional layout, so compat behavior is fragile; firmware-facing numeric limits are hard-coded and tightly coupled to old hardware generations.
- Study notes: treat this as the old-driver ABI map. The most useful anchors are `scb_t`, `adapter_t`, `uioctl_t`/`nitioctl_t`, and the mailbox command constant block.
