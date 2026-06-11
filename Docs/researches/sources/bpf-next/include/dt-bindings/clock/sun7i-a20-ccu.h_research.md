# Research: sources/bpf-next/include/dt-bindings/clock/sun7i-a20-ccu.h

Source group: `group-003729-1cac56a500bf`
Grouped report: `Docs/researches/groups/group-003729-1cac56a500bf_research.md`

## `sources/bpf-next/include/dt-bindings/clock/sun7i-a20-ccu.h`
Purpose: A20 extension layer over the A10 CCU binding. Important symbols: includes `sun4i-a10-ccu.h` and appends `CLK_MBUS`, `CLK_HDMI1_SLOW`, `CLK_HDMI1`, `CLK_OUT_A`, `CLK_OUT_B`. Dependencies/integration: leverages A10 ABI compatibility while exposing A20 additions. Risks/study: inclusion means all A10 IDs remain valid; only the appended tail is A20-specific.
