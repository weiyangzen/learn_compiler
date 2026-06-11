# Research: sources/bpf-next/sound/soc/tegra/tegra210_sfc.c

Source group: `group-004398-e9ac9488b048`
Grouped report: `Docs/researches/groups/group-004398-e9ac9488b048_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra210_sfc.c`
- Purpose: Tegra210 sample-frequency-converter driver with a large built-in coefficient database, rate-index mapping, CIF setup, mono/stereo conversion controls, DAPM-triggered RAM programming, and runtime PM.
- Important symbols: `tegra210_sfc_rates[]` enumerates supported sample rates; `coef_addr_table[][]` maps input/output rate indices to one of many 64-word coefficient tables, `NULL` for bypass, or `-EOPNOTSUPP` sentinel for unsupported pairs; `tegra210_sfc_write_coeff_ram()` loads the selected table and enables coefficient RAM.
- Dependencies/integration: uses `tegra_set_cif()` and registers as `nvidia,tegra210-sfc`; RX `startup` clears coefficient enable and soft-resets, RX/TX `hw_params` record rate indices, and TX DAPM `PRE_PMU` calls `tegra210_sfc_init()` to program RAM.
- Risks: DAI capabilities advertise `S8`, but CIF programming rejects it; mono/stereo conversion controls only update software fields and take effect on the next CIF programming event; unsupported conversions depend on the sentinel matrix being correct, so table/index mismatches fail at runtime rather than compile time.
- Study notes: `TEGRA210_SFC_RX_FREQ`/`TX_FREQ` receive the rate-table index, not raw Hz; most of the file is coefficient data, so the control flow around `rate_to_idx`, `startup`, `hw_params`, and `PRE_PMU` is the key logic to read.
