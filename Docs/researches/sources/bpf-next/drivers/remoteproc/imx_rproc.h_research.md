# Research: sources/bpf-next/drivers/remoteproc/imx_rproc.h

Source group: `group-003135-d6bf4b6426bd`
Grouped report: `Docs/researches/groups/group-003135-d6bf4b6426bd_research.md`

## `sources/bpf-next/drivers/remoteproc/imx_rproc.h`
- Purpose: shared i.MX remoteproc configuration header used by both the generic M-core driver and the DSP-specific driver.
- Important symbols/config: `struct imx_rproc_att` models device/system address windows plus flags; `struct imx_rproc_plat_ops` abstracts backend lifecycle operations; `struct imx_rproc_dcfg` carries register bitfields, translation table, feature flags, and SCMI identifiers `cpuid`/`lmid`.
- Dependencies/integration: consumed as static SoC match data in `imx_rproc.c` and wrapped by `imx_dsp_rproc.c`.
- Risks/study notes: comments show `lmid` is “Logcial Machine” typo only; `flags` and `ops` are extensibility points, so understanding concrete callers is necessary before changing layout or semantics.
