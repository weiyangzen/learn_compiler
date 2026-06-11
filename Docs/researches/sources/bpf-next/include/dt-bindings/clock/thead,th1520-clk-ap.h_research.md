# Research: sources/bpf-next/include/dt-bindings/clock/thead,th1520-clk-ap.h

Source group: `group-003730-72c407d5f240`
Grouped report: `Docs/researches/groups/group-003730-72c407d5f240_research.md`

## `sources/bpf-next/include/dt-bindings/clock/thead,th1520-clk-ap.h`
Purpose: TH1520 AP-side clock binding IDs, with one numeric namespace for top-level/AP clocks and a second reused namespace for VO-specific clocks starting again at zero. Important symbols: AP clocks cover PLLs, CPU/interconnect, AHB/APB/AXI domains, multimedia, storage, GMAC, UART/I2C/GPIO, timers, SRAM, and `CLK_PLL_GMAC_100M`; VO clocks cover GPU/DPU/HDMI/MIPI-DSI/display fabric clocks. Dependencies/integration: drivers must know which clock controller instance each namespace applies to, since the VO block intentionally reuses low integers. Risks/study notes: the namespace reuse is the main trap; consumers cannot treat all `CLK_*` values in the file as globally unique.
