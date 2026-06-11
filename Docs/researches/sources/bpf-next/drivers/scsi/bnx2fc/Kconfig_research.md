# Research: sources/bpf-next/drivers/scsi/bnx2fc/Kconfig

Source group: `group-003189-fca1d2f2252c`
Grouped report: `Docs/researches/groups/group-003189-fca1d2f2252c_research.md`

## `sources/bpf-next/drivers/scsi/bnx2fc/Kconfig`
- Purpose: exposes the driver as `CONFIG_SCSI_BNX2X_FCOE`.
- Important configuration: tristate module, depends on `PCI`, `LIBFC`, and `LIBFCOE`, and selects networking/Broadcom plumbing (`NETDEVICES`, `ETHERNET`, `NET_VENDOR_BROADCOM`, `CNIC`).
- Integration/risk/study notes: build is gated on both SCSI FC libraries and the Broadcom CNIC stack, which matches the code’s direct use of libfc/libfcoe plus CNIC ULP callbacks.
