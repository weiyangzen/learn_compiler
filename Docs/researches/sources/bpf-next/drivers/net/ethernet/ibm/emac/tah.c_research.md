# Research: sources/bpf-next/drivers/net/ethernet/ibm/emac/tah.c

Source group: `group-002474-ff409c500fcb`
Grouped report: `Docs/researches/groups/group-002474-ff409c500fcb_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/tah.c`
Purpose: platform driver and small helper API for the TAH checksum-assist block.

- Important symbols: `tah_attach`, `tah_detach`, `tah_reset`, `tah_probe`, `tah_dump_regs`.
- Configuration/HW behavior: `tah_reset()` performs soft reset and programs mode register for checksum verification, 10KB TX FIFO, and related enable bits.
- Dependencies: uses `tah.h` register/state definitions and `core.h` ethtool register header types.
- Integration role: EMAC core attaches to TAH when available, resets it during EMAC reconfiguration, and enables TX checksum offload / SG TX behavior for gige paths.
- Risks: attach/detach currently only update a user count; no channel-specific programming occurs despite the API taking `channel`. Timeout handling is a tight decrement loop with only a printk on failure.
- Study notes: this block is deliberately thin; most feature semantics show up in `core.c` where `EMAC_FTR_HAS_TAH` changes TX/RX checksum behavior and bad-descriptor masks.
