# Research: sources/bpf-next/drivers/scsi/myrb.h

Source group: `group-003247-23b8490f2a7e`
Grouped report: `Docs/researches/groups/group-003247-23b8490f2a7e_research.md`

## `sources/bpf-next/drivers/scsi/myrb.h`
Purpose: ABI/header for the older DAC960 V1 firmware path. It defines controller limits, firmware opcodes/status codes, packed mailbox formats, enquiry/configuration reply layouts, per-controller state (`struct myrb_hba`), and MMIO register maps for LA/PG/PD families.

Important symbols/configuration: `enum myrb_cmd_opcode` is the command surface; `MYRB_STATUS_*` values are firmware return codes reused across multiple command classes; `union myrb_cmd_mbox` encodes the 13-byte-on-wire mailbox variants (`type3`, `type4`, `type5`, `typeX`); `struct myrb_enquiry`, `myrb_enquiry2`, `myrb_ldev_info`, `myrb_pdev_state`, `myrb_config2`, and `myrb_dcdb` are firmware-facing DMA payloads; `struct myrb_hba` carries mailbox rings, DMA pools, controller capabilities, monitor flags, and hardware-specific function pointers.

Dependencies/integration role: tightly coupled to Linux PCI/SCSI primitives (`struct pci_dev`, `Scsi_Host`, workqueues, completions, DMA pools, spinlocks, mutexes) and to the controller firmware’s exact byte layout. It is the contract that a V1 implementation file would use to marshal commands, consume status mailboxes, and interpret controller metadata.

Risks: the file relies heavily on packed enums, packed structs, and C bitfields for on-wire/MMIO ABI, which is brittle across endianness/compiler assumptions; many status codes intentionally alias the same numeric value, so callers must interpret them in command context; V1 DMA address fields inside request payloads are mostly `u32`, so any implementation must preserve the controller’s apparent 32-bit DMA expectations.

Study notes: read this as a hardware protocol map, not normal business logic. The most important flow is `myrb_cmdblk` -> `union myrb_cmd_mbox` -> DMA/status mailbox ring in `struct myrb_hba`, then the LA/PG/PD register offsets/doorbells that move those mailboxes to firmware.
