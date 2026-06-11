# Research: sources/bpf-next/include/dt-bindings/reset/sun8i-h3-ccu.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun8i-h3-ccu.h`
Purpose: Allwinner H3 CCU reset map for PHYs, MBUS, many bus peripherals, display/media, audio, and serial blocks. Important symbols include the note that `RST_BUS_SCR1` is “new resets imported in H5,” showing cross-family sharing. Dependencies/integration: flat CCU reset namespace for H3/H5-related support. Risks/study notes: compatibility reuse across H3 and H5 should be verified per consumer because the tail extension changes available IDs.
