# Research: sources/bpf-next/include/dt-bindings/clock/sophgo,sg2044-clk.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sophgo,sg2044-clk.h`
Purpose: flat clock-ID ABI for the SG2044 top clock controller. Important symbols: divider IDs `CLK_DIV_*` `0..56`, mux IDs `CLK_MUX_*` `57..71`, gate IDs `CLK_GATE_*` `72..142` covering AP/RP/TPU/NOC, DDR channels, timers, UART/SD/eMMC/Ethernet. Dependencies/integration: consumed by DT clock specifiers and the matching SG2044 clock driver. Risks/study: numbering is ABI-stable; mixed divider/mux/gate namespaces in one enum means any renumbering or insertion breaks DTS consumers.
