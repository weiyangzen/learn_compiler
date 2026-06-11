# Research: sources/bpf-next/include/dt-bindings/reset/amlogic,meson-axg-audio-arb.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/amlogic,meson-axg-audio-arb.h`
Purpose: Meson AXG audio arbiter channel IDs. Important symbols: `AXG_ARB_TODDR_*` and `FRDDR_*`. Dependencies: none. Integration: DTS can identify DMA reader/writer channels in the AXG audio fabric. Risks/study: this is not a reset header despite path/name grouping; it is a channel-index ABI.
