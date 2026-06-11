# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_nm.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_nm.c`
Purpose: ops for `parent * N / M` clocks, with optional fractional mode, sigma-delta modulation, fixed post-dividers, and rate bounds. Important symbols/config: `ccu_nm_find_best()`, fractional and SDM exact-rate branches, and `min_rate`/`max_rate` clamping in `determine_rate()`. Dependencies/integration: core building block for audio/video PLLs in multiple SoC drivers, relying on `ccu_frac` and `ccu_sdm` helpers. Risks/study notes: the programming path changes behavior substantially depending on whether the requested rate matches a fractional or SDM table entry.
