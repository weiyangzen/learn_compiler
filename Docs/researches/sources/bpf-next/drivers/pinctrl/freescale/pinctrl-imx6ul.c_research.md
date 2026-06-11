# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx6ul.c

Source group: `group-002998-2dd5c22f756d`
Grouped report: `Docs/researches/groups/group-002998-2dd5c22f756d_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-imx6ul.c`
- Purpose: Supports two related pinctrl blocks: main i.MX6UL IOMUXC and i.MX6ULL SNVS/LPSR-style pads, selected via device-tree match data.
- Important symbols/configuration: Two pad enums/arrays exist: `imx6ul_pinctrl_pads[]` and `imx6ull_snvs_pinctrl_pads[]`; `imx6ull_snvs_pinctrl_info` sets `.flags = ZERO_OFFSET_VALID`; `imx6ul_pinctrl_probe()` uses `of_device_get_match_data()` and returns `-ENODEV` if absent.
- Dependencies/integration: OF matches `"fsl,imx6ul-iomuxc"` and `"fsl,imx6ull-iomuxc-snvs"` with per-compatible `.data` pointers. This is one of the first files here where runtime selection matters.
- Risks/study notes: The split main/SNVS support is easy to miss because the file name mentions only `imx6ul`. `ZERO_OFFSET_VALID` is a key quirk for understanding how the common core interprets register offsets.
