# Research: sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mp/sys/metrics.json

Source group: `group-004449-fbda0b8ee188`
Grouped report: `Docs/researches/groups/group-004449-fbda0b8ee188_research.md`

## `sources/bpf-next/tools/perf/pmu-events/arch/arm64/freescale/imx8mp/sys/metrics.json`
This large metrics file exposes i.MX8MP DDR bandwidth by initiator using direct `imx8_ddr0@axid-read/write,...@` perf expressions. Important configuration is the escaped filter syntax (`axi_mask`, `axi_id`) and the many per-master metrics (`a53`, `supermix`, `3d`, `lcdif1`, `vpu1`, `usb1`, etc.), all scaled as KB from raw beat counts. It integrates as a per-IP traffic attribution layer; the main risks are copy/paste maintenance errors and parser fragility, because the strings encode raw PMU syntax rather than symbolic event names.
