# Research: sources/bpf-next/drivers/scsi/bnx2i/Kconfig

Source group: `group-003190-b35870a775de`
Grouped report: `Docs/researches/groups/group-003190-b35870a775de_research.md`

## `sources/bpf-next/drivers/scsi/bnx2i/Kconfig`
Purpose: Kconfig entry for building the `bnx2i` iSCSI offload driver.

Important symbols/configuration: `config SCSI_BNX2_ISCSI`, `tristate`, dependencies on `NET` and `PCI`, and selects for `SCSI_ISCSI_ATTRS`, `NETDEVICES`, `ETHERNET`, `NET_VENDOR_BROADCOM`, `CNIC`.

Dependencies: kernel config system and the CNIC/Broadcom networking stack.

Integration role: gates whether the driver and its transport registration code are compiled and linked.

Risks: the hard `select CNIC` shows tight coupling to the CNIC offload framework; this is not a standalone software iSCSI initiator.

Study notes: minimal file, but it explains the module’s placement: SCSI transport frontend on top of Broadcom/QLogic offload networking.
