# Research: sources/bpf-next/include/dt-bindings/thermal/tegra194-bpmp-thermal.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/thermal/tegra194-bpmp-thermal.h`
Tegra194 BPMP thermal-zone IDs, extending the Tegra186-style set with `TJ_MAX`. Same role and same caveat: these are firmware ABI indices, not arbitrary enums. Study note: numbering again starts at `2`, so consumers should not infer zero-based arrays without checking the driver.
