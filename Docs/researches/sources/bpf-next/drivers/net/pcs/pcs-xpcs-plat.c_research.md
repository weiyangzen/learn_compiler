# Research: sources/bpf-next/drivers/net/pcs/pcs-xpcs-plat.c

Source group: `group-002691-80f75dfca058`
Grouped report: `Docs/researches/groups/group-002691-80f75dfca058_research.md`

## `sources/bpf-next/drivers/net/pcs/pcs-xpcs-plat.c`
**Purpose:** platform wrapper exposing a memory-mapped DW XPCS as a synthetic MDIO device/bus. **Important symbols/config:** supports direct or indirect register windows, 16- or 32-bit I/O widths, runtime-PM-wrapped read/write methods, internal MDIO bus creation, and a single MDIO device at address `0`; `device_get_match_data()` is passed through as platform data to the MDIO device. **Dependencies/integration:** bridges platform resources/clocks/PM into the generic `pcs-xpcs` MDIO-based core. **Risks/study notes:** address formatting/page-selection logic is core to correctness; bad resource sizing or wrong `reg-io-width` breaks all register access.
