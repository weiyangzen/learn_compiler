# Research: sources/bpf-next/include/dt-bindings/reset/realtek,rtd1195.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/realtek,rtd1195.h`
Purpose: RTD1195 reset bindings split across several hardware banks: soft reset 1/2/3 and ISO reset. Important symbols are bank-local bit indices such as `RTD1195_RSTN_*` and `RTD1195_ISO_RSTN_*`. Dependencies/integration: DTS and driver must preserve bank context; the numeric IDs are not globally unique across all banks. Risks/study notes: reset polarity is encoded in the `RSTN` naming convention, suggesting active-low semantics.
