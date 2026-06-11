# Research: sources/bpf-next/include/dt-bindings/reset/sama7g5-reset.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sama7g5-reset.h`
Purpose: Very small SAMA7G5 reset binding exposing three USB PHY resets. Important symbols are `SAMA7G5_RESET_USB_PHY1..3`. Dependencies/integration: DT consumers of the SAMA7G5 reset controller use a tiny fixed namespace. Risks/study notes: IDs start at `4`, implying lower values are reserved or defined elsewhere in hardware; consumers must not assume zero-based continuity.
