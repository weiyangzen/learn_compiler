# Research: sources/bpf-next/include/dt-bindings/reset/stih407-resets.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/stih407-resets.h`
Purpose: STiH407 binding covering both powerdown requests and reset lines, plus separate Picophy resets. Important symbols split `*_POWERDOWN`, `*_SOFTRESET`, and `PICOPHY*_RESET`. Dependencies/integration: a single header feeds multiple controller semantics: power gating, soft reset, and PHY reset. Risks/study notes: identical low integers recur across those semantic groups, so provider context is mandatory.
