# Research: sources/bpf-next/drivers/net/ethernet/ibm/emac/tah.h

Source group: `group-002474-ff409c500fcb`
Grouped report: `Docs/researches/groups/group-002474-ff409c500fcb_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/emac/tah.h`
Purpose: declarations and register definitions for the TAH helper block.

- Important symbols: `struct tah_regs`, `struct tah_instance`, `TAH_MR_*` bit definitions, and optional API prototypes/stubs.
- Configuration: APIs become no-ops or `-ENXIO` when `CONFIG_IBM_EMAC_TAH` is disabled.
- Dependencies: used by `core.h`, `core.c`, and `tah.c`.
- Integration role: lets the EMAC core optionally expose checksum-offload related behavior without hard-linking the implementation.
- Risks: register model is minimal; only the mode register is actively manipulated in visible code.
- Study notes: pair this with `emac_tx_csum()` and `emac_rx_csum()` in `core.c` to see how TAH affects packet checksum state.
