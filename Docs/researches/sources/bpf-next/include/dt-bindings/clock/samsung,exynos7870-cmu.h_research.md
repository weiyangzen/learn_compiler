# Research: sources/bpf-next/include/dt-bindings/clock/samsung,exynos7870-cmu.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/samsung,exynos7870-cmu.h`
Exynos7870 follows the same per-domain Samsung model with sections like `MIF`, `DISPAUD`, `FSYS`, `G3D`, `ISP`, `MFCMSCL`, and `PERI`. Each section defines its own mux/output/gate namespace and often a `*_NR_CLK` bound, so integration is provider-local rather than global; suffixes like `GOUT`, `MOUT`, `DOUT` are the main semantic signal.
