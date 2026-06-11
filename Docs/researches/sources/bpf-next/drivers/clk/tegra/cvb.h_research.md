# Research: sources/bpf-next/drivers/clk/tegra/cvb.h

Source group: `group-001193-1f0e753bec12`
Grouped report: `Docs/researches/groups/group-001193-1f0e753bec12_research.md`

## `sources/bpf-next/drivers/clk/tegra/cvb.h`
- Schema/header for Tegra CVB handling: defines rail alignment, polynomial coefficients, per-frequency entries, optional DFLL tuning data, and the full `cvb_table` consumed by `cvb.c`.
- Important constants and layouts are `MAX_DVFS_FREQS`, `struct rail_alignment`, `struct cvb_coefficients`, `struct cvb_table_freq_entry`, `struct cvb_cpu_dfll_data`, and `struct cvb_table`; the exported API is just add/remove OPP table helpers.
- Integration role is as a shared contract between Tegra clock/DVFS code and OPP-building logic; study note is that `speedo_scale` and `voltage_scale` are explicit table metadata, so table authors must encode units carefully rather than assuming raw millivolts.
