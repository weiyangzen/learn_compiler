# Research: sources/bpf-next/include/dt-bindings/reset/sun55i-a523-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun55i-a523-ccu.h`
Purpose: Allwinner A523 main CCU reset bindings for buses, media, networking, USB/PCIe, and display. Important symbols include distinct display top domains, multiple MIPI DSI/TCON/LVDS instances, and a combined `RST_BUS_PCIE_USB3`. Dependencies/integration: flat reset namespace for the A523 main CCU. Risks/study notes: several generic-sounding names like `RST_BUS_3` are opaque without the manual, so deeper work should cross-check hardware documentation.
