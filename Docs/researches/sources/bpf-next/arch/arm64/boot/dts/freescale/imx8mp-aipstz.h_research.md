# Research: sources/bpf-next/arch/arm64/boot/dts/freescale/imx8mp-aipstz.h

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/freescale/imx8mp-aipstz.h`
Purpose: binding constants for i.MX8MP AIPSTZ access-control/firewall configuration. Key symbols are consumer types (`IMX8MP_AIPSTZ_MASTER`, `IMX8MP_AIPSTZ_PERIPH`), master/peripheral option bits (`MPL/MTW/MTR/MBW`, `TP/WP/SP/BW`), and master IDs like `EDMA`, `CA53`, `HIFI4`, `CM7`; integration is DTS/security configuration, and a visible risk is that `IMX8MP_AIPSTZ_SDMA2` and `IMX8MP_AIPSTZ_SDMA3` both map to `3`, which may be an intentional alias or a bug worth verifying against the binding spec.
