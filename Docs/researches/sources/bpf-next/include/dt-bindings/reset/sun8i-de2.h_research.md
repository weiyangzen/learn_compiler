# Research: sources/bpf-next/include/dt-bindings/reset/sun8i-de2.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/sun8i-de2.h`
Purpose: Dedicated display engine 2 reset IDs for mixer, writeback, and rotator blocks. Important symbols are just `RST_MIXER0`, `RST_MIXER1`, `RST_WB`, and `RST_ROT`. Dependencies/integration: separate provider from the main CCU, likely under the DE2 block. Risks/study notes: this narrow scope is useful when tracing display pipeline ownership because these resets do not live in the main CCU namespace.
