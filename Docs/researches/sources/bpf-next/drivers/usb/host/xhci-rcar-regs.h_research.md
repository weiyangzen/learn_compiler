# Research: sources/bpf-next/drivers/usb/host/xhci-rcar-regs.h

Source group: `group-003439-829b55960094`
Grouped report: `Docs/researches/groups/group-003439-829b55960094_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-rcar-regs.h`
- Purpose: Renesas R-Car Gen2/Gen3 register offsets and magic values used by the platform driver.
- Important symbols/config: FW download registers (`RCAR_USB3_DL_CTRL`, `RCAR_USB3_FW_DATA0`), interrupt enable bits, PLL-active mask, clock/config/polarity registers, and canned programming values for Gen2 startup.
- Dependencies: standard bit macros only.
- Integration role: hardware definition layer consumed by `xhci-rcar.c` for firmware download, startup, and interrupt enable.
- Risks: the file is mostly magic constants; correctness depends entirely on exact SoC register semantics.
- Study notes: note the split between status/control offsets and the fixed initialization values for Gen2-only bring-up.
