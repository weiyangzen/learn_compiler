# Research: sources/bpf-next/include/dt-bindings/clock/exynos5260-clk.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/exynos5260-clk.h`
Purpose: Exynos5260 per-CMU clock ID catalog. Important symbols: large `TOP_*` tree, then separate sections for `EGL`, `KFC`, `MIF`, `G3D`, `AUD`, `MFC`, `GSCL`, `FSYS`, `PERI`, `DISP`, `G2D`, and `ISP`. Dependencies/integration: each CMU/provider exports its own local namespace to DTS consumers. Risks/study notes: numbering restarts within each CMU block, and many IDs encode topology (`MOUT`, `DOUT`, `CLK`, `PHYCLK`) rather than a simple peripheral list.
