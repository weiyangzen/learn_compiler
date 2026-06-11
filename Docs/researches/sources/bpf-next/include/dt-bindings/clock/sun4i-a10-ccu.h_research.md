# Research: sources/bpf-next/include/dt-bindings/clock/sun4i-a10-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun4i-a10-ccu.h`
Purpose: classic Allwinner A10 CCU binding. Important symbols: root clocks plus AHB/APB gate sections, peripheral clocks, DRAM gates, and display-engine clocks. Dependencies/integration: foundational header reused by later SoCs and by `sun7i-a20-ccu.h`. Risks/study: numbering begins at `1`, not `0`; dual-license heritage and long-lived ABI mean even odd placements and omissions are fixed.
