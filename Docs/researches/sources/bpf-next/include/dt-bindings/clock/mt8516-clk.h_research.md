# Research: sources/bpf-next/include/dt-bindings/clock/mt8516-clk.h

Source group: `group-003723-1db14f122424`
Grouped report: `Docs/researches/groups/group-003723-1db14f122424_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mt8516-clk.h`
Purpose: MT8516 base binding header for apmixed, infra, topckgen, and audsys clocks. Important symbols include a large `CLK_TOP_*` space with both root/divided clocks and selector outputs, plus audio-specific divider exports.
Dependencies/integration: foundational for MT8516 itself and reused by MT8167 via inclusion. Risks/study notes: because another header extends this one by offset, its `*_NR_CLK` values are externally significant and effectively frozen ABI.
