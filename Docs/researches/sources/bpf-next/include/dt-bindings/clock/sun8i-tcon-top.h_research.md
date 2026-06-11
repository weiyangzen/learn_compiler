# Research: sources/bpf-next/include/dt-bindings/clock/sun8i-tcon-top.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun8i-tcon-top.h`
Purpose: tiny namespace for the sun8i TCON-top block. Important symbols: `CLK_TCON_TOP_TV0`, `TV1`, `DSI`. Dependencies/integration: separate provider from the main CCU for display-top routing. Risks/study: minimal header, but it shows sunxi sometimes models display routing clocks as independent providers.
