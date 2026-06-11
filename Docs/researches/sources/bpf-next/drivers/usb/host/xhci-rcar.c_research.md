# Research: sources/bpf-next/drivers/usb/host/xhci-rcar.c

Source group: `group-003439-829b55960094`
Grouped report: `Docs/researches/groups/group-003439-829b55960094_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-rcar.c`
- Purpose: Renesas R-Car/RZ platform frontend that plugs SoC-specific firmware, PLL, reset, and startup quirks into generic platform xHCI glue.
- Important symbols/config: firmware names `r8a779x_usb3_v1.dlmem` and `..._v3.dlmem`, Gen2 detection helper, startup hooks for R-Car and RZ/G3E, firmware download path `xhci_rcar_download_firmware()`, PLL wait helper, resume quirk, and `xhci_plat_priv` instances selected by OF match table.
- Dependencies: `xhci-plat`, R-Car/RZG3E/RZV2M register headers, firmware loader, OF compatible matching, reset and polling helpers.
- Integration role: binds compatible strings to platform-private quirk bundles; most devices ultimately call `xhci_plat_probe()` with the appropriate `xhci_plat_priv`.
- Risks: firmware download and PLL-ready polling are mandatory for some variants; incorrect firmware selection across Gen2/Gen3 is explicitly warned about in comments; resume path redownloads firmware and restarts hardware, so PM correctness depends on device-specific state retention.
- Study notes: the macro `SET_XHCI_PLAT_PRIV_FOR_RCAR` captures the common R-Car recipe: no 64-bit DMA, slow suspend, firmware init, start hook, and resume hook.
