# Research: sources/bpf-next/drivers/memory/tegra/tegra210-emc-table.c

Source group: `group-002276-63dc7a39f964`
Grouped report: `Docs/researches/groups/group-002276-63dc7a39f964_research.md`

## `sources/bpf-next/drivers/memory/tegra/tegra210-emc-table.c`
Purpose: Reserved-memory loader for Tegra210 EMC timing tables.

Important symbols/configuration:
- `TEGRA_EMC_MAX_FREQS` limits scanning to 16 timing entries.
- `tegra210_emc_table_device_init()`: maps a reserved-memory region, counts entries until `revision == 0`, and assigns the first table as `nominal` and the second as `derated`.
- `tegra210_emc_table_device_release()`: unmaps the table.
- `tegra210_emc_table_ops` and `RESERVEDMEM_OF_DECLARE(...)`: binds the loader to reserved-memory nodes compatible with `"nvidia,tegra210-emc-table"`.

Dependencies:
- Linux reserved-memory framework.
- `struct tegra210_emc` and `struct tegra210_emc_timing` from `tegra210-emc.h`.

Integration role:
- Supplies the raw timing-table blobs consumed by `tegra210-emc-core.c`. Without this hook, the core driver would have no frequency table or revision metadata.

Risks:
- Assumes the table is a flat array of `struct tegra210_emc_timing` in reserved memory and uses `revision == 0` as the terminator.
- Only two tables are supported semantically; extra tables log a warning and are ignored.
- If derated and nominal entry counts differ, initialization fails.

Study notes:
- This file defines the data-loading contract for Tegra210 EMC timing blobs.
- It is small but critical because the rest of the Tegra210 EMC stack trusts the mapped table contents almost completely.
