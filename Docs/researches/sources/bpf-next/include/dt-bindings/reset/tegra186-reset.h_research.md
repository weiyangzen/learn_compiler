# Research: sources/bpf-next/include/dt-bindings/reset/tegra186-reset.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/reset/tegra186-reset.h`
Large Tegra186 reset ID catalog for BPMP/firmware-controlled resets. The header defines a flat, firmware-facing ID space (`TEGRA186_RESET_*`) including engines, buses, display subunits, AON/BPMP/SCE domains, UFS, UPHY lanes, and a terminal `TEGRA186_RESET_SIZE`; it is central DT/firmware ABI for reset requests. Risks are high: packed numbering, reserved semantic groupings, and comments like `UFSHC_LP_SEQ` indicate IDs with behavior beyond simple bit toggles.
