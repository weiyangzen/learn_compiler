# Research: sources/bpf-next/drivers/scsi/mvsas/mv_defs.h

Source group: `group-003245-696fc8fcf11b`
Grouped report: `Docs/researches/groups/group-003245-696fc8fcf11b_research.md`

## `sources/bpf-next/drivers/scsi/mvsas/mv_defs.h`
- Purpose: central constant catalog for the Marvell SAS driver: chip IDs, queue sizes, register bits, protocol encodings, and command/status layout flags.
- Important symbols: chip flavors, queue/ring sizes, max phys/devices, global and per-port register-bit definitions, TX/RX ring field encodings, PHY event bits, STP/SSP/SMP command-table constants, and PCI config bit masks.
- Dependencies: none beyond general kernel integer definitions and includer-provided SAS constants.
- Integration role: shared semantic layer for all `mvsas` source files.
- Risks: some bit positions are reused across families, e.g. `CINT_I2C_SLAVE` and `CINT_NON_SPEC_NCQ_ERROR` both map to bit 25, so callers must know which hardware family they are talking to. This header is effectively part of the hardware ABI for MMIO programming.
- Study notes: reading this header first makes the init and interrupt code in `mv_64xx.c` and `mv_94xx.c` much easier to follow.
