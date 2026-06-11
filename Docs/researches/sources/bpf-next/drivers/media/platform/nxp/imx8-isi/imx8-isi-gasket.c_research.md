# Research: sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-gasket.c

Source group: `group-002193-b775997225d0`
Grouped report: `Docs/researches/groups/group-002193-b775997225d0_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/imx8-isi/imx8-isi-gasket.c`

- Purpose: SoC-specific gasket programming for bridging upstream CSI/parallel data into the ISI.
- Important symbols: `mxc_imx8_gasket_ops` programs per-port i.MX8MN/MP gasket registers with width, height, CSI-2 data type, and dual-component mode for YUV422; `mxc_imx93_gasket_ops` programs the i.MX93 camera mux register and selects MIPI vs parallel source type.
- Dependencies: regmap-backed syscon access, media-bus frame descriptors, and the `mxc_gasket_ops` hook interface from `imx8-isi-core.h`.
- Integration role: called from crossbar stream enable/disable to configure the SoC glue block before upstream streaming starts.
- Risks: `port` is unused for i.MX93, matching the single shared register model visible here; correctness depends on the caller supplying a valid single-entry frame descriptor with CSI-2 metadata.
- Study notes: this file is where MIPI CSI-2 data type values cross the boundary from media-bus metadata into SoC control registers; YUV422 dual-component handling mirrors comments elsewhere about 16-bit sample packing.
