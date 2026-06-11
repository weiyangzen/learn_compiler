# Research: sources/bpf-next/include/dt-bindings/clock/exynos850.h

Source group: `group-003721-1491da24ee3a`
Grouped report: `Docs/researches/groups/group-003721-1491da24ee3a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/exynos850.h`
Purpose: Exynos850 multi-CMU clock binding. Important symbols: top shared PLL routing, then dedicated `APM`, `AUD`, `CMGP`, `CPUCL0/1`, `G3D`, `HSI`, `IS`, `MFCMSCL`, `PERI`, `CORE`, and `DPU` domains with `MOUT`/`DOUT`/`GOUT` nodes. Dependencies/integration: per-domain clock providers use these IDs in DTS. Risks/study notes: some short section names repeat (`CMU_CORE`, `CMU_PERI`) with their own local numbering; consumers need the right provider phandle, not just the right numeric ID.
