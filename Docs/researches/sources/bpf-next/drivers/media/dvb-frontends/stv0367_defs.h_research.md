# Research: sources/bpf-next/drivers/media/dvb-frontends/stv0367_defs.h

Source group: `group-002122-7529cc02ff08`
Grouped report: `Docs/researches/groups/group-002122-7529cc02ff08_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/stv0367_defs.h`
- Purpose: Default register tables and table-selection metadata for STV0367 generic and Digital Devices board profiles.
- Important symbols: `struct st_register`, table selectors `STV0367_DEFTAB_*` and `STV0367_TAB_*`, the concrete arrays `def0367ter`, `def0367cab`, `def0367dd_ofdm`, `def0367dd_qam`, `def0367dd_base`, and the 2D pointer table `stv0367_deftabs`.
- Dependencies: `stv0367_regs.h` for register symbols.
- Integration role: Supplies bulk init/default register programming consumed by `stv0367_write_table()` in the driver. The DDB profile splits base, OFDM, and QAM tables to support runtime mode switching.
- Risks: These tables are effectively firmware constants; errors are hard to localize because logic assumes they are correct. Comments show board-specific overrides and some historical uncertainty.
- Study notes: Treat this file as the hardware recipe book. The end-of-table sentinel is `{0x0000, 0x00}`; any missing or reordered sentinel would break init loops.
