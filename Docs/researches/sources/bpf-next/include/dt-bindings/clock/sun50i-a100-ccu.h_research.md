# Research: sources/bpf-next/include/dt-bindings/clock/sun50i-a100-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun50i-a100-ccu.h`
Purpose: Allwinner A100 main CCU subset. Important symbols: limited exported PLL/root IDs, then large peripheral/media/audio/USB/display/CSI ranges with consistent `CLK_BUS_*` separation. Dependencies/integration: consumed by A100 CCU driver and DT nodes. Risks/study: this header exposes only the clocks needed for DT ABI, not every hardware mux/divider; gaps are therefore expected.
