# Research: sources/bpf-next/include/dt-bindings/clock/exynos5433.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/exynos5433.h`
Purpose: very large Exynos5433 clock binding spanning many CMU blocks (`TOP`, `CPIF`, `MIF`, `PERIC`, `PERIS`, `FSYS`, `G2D`, `DISP`, `AUD`, `BUS*`, `G3D`, `GSCL`, `APOLLO`, `ATLAS`, `MSCL`, `MFC`, `HEVC`, `ISP`, `CAM0`, `CAM1`, `IMEM`). Important symbols: `MOUT`/`DIV`/`GOUT`-style topology nodes per block, with many fabric, QoS, SMMU, and PPMU clocks. Dependencies/integration: per-CMU local namespaces are used by the Samsung clock driver and DTS consumers. Risks/study notes: this is register-topology-heavy rather than consumer-only; IDs restart in each CMU section, so the provider context is essential.
