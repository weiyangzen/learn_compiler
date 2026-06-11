# Research: sources/bpf-next/drivers/platform/x86/intel/int3472/tps68470_board_data.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/int3472/tps68470_board_data.c`
- Purpose: static board-specific regulator/GPIO wiring data for TPS68470-backed INT3472 systems.
- Important symbols: many `regulator_init_data` blocks, GPIO lookup tables for specific sensors, optional software node for MSI daisy-chain GPIO property, DMI-based `int3472_tps68470_board_data_table`.
- Dependencies/integration: used by `tps68470.c` to populate MFD child platform data and GPIO lookup tables.
- Risks/study notes: device match requires both DMI match and exact `dev_name`; same platform can expose different `INT3472` instance names, hence separate Surface Go vs Go 3 entries.
