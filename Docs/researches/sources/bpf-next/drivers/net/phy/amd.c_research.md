# Research: sources/bpf-next/drivers/net/phy/amd.c

Source group: `group-002692-70331273f5bb`
Grouped report: `Docs/researches/groups/group-002692-70331273f5bb_research.md`

## `sources/bpf-next/drivers/net/phy/amd.c`
- Purpose: minimal phylib driver for AMD/Altima AM79C874 and AC101L PHYs with interrupt support.
- Important symbols: `MII_AM79C_IR` and related mask/status bits define the entire device-specific behavior; `am79c_ack_interrupt()` clears both standard and vendor interrupt state.
- Dependencies/integration: entirely phylib/C22-based, using `config_intr` and `handle_interrupt` only. No private data, no custom status/aneg logic.
- Risks/study notes: behavior is intentionally thin; if link issues appear, most resolution will come from generic phylib paths rather than this driver. Interrupt semantics are the only vendor-specific surface here.
