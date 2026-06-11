# Research: sources/bpf-next/drivers/usb/host/xhci-rzg3e-regs.h

Source group: `group-003439-829b55960094`
Grouped report: `Docs/researches/groups/group-003439-829b55960094_research.md`

## `sources/bpf-next/drivers/usb/host/xhci-rzg3e-regs.h`
- Purpose: register definitions for Renesas RZ/G3E xHCI host-specific setup.
- Important symbols/config: interrupt enable register `RZG3E_USB3_HOST_INTEN`, per-pipe control register macro `RZG3E_USB3_HOST_U3P0PIPESC(x)`, and enable bits/mask `RZG3E_USB3_HOST_INTEN_ENA`.
- Dependencies: `BIT()` macro only.
- Integration role: used by `xhci-rcar.c` for RZ/G3E-specific startup sequencing.
- Risks: small hardware-definition file with magic offsets; correctness depends on exact register layout.
- Study notes: only the pieces needed for initial pipe programming and interrupt enable are exposed here.
