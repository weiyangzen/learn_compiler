# Research: sources/bpf-next/include/dt-bindings/reset/pistachio-resets.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/pistachio-resets.h`
Purpose: Reset IDs for the Pistachio SoC controller. Important symbols enumerate peripheral resets plus `PISTACHIO_RESET_MAX`. Dependencies/integration: single namespace consumed by DTS and the Pistachio reset driver. Risks/study notes: `PISTACHIO_RESET_MAX` equals the highest ID, not an element count, so code must not assume `MAX + 1` semantics without checking the driver.
