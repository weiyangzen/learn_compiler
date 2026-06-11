# Research: sources/bpf-next/drivers/staging/media/imx/imx-ic-prp.c

Source group: `group-003333-17a39a797ab7`
Grouped report: `Docs/researches/groups/group-003333-17a39a797ab7_research.md`

## `sources/bpf-next/drivers/staging/media/imx/imx-ic-prp.c`
Implements the IC preprocess routing subdevice with one sink and two mirrored source pads; it negotiates YUV/RGB bus formats, validates graph topology, tracks CSI vs VDIC source, and turns streaming into an `ipu_set_ic_src_mux()` configuration plus upstream `s_stream()`. Dependencies are media graph APIs and the IMX media format helpers; integration role is graph-level routing rather than buffering or scaling. Risks are mostly topological: the code forbids VDIC plus PRPENC simultaneously, exposes only mirrored source formats, and relies on link validation to derive `csi_id`.
