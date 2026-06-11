# Research: sources/bpf-next/include/dt-bindings/reset/nuvoton,ma35d1-reset.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/nuvoton,ma35d1-reset.h`
Purpose: Flat reset enumeration for Nuvoton MA35D1. Important symbols run from `MA35D1_RESET_CHIP` through `MA35D1_RESET_SSPCC`, with `MA35D1_RESET_COUNT` giving total binding size. Dependencies/integration: used directly in DT reset cells for a single controller namespace. Risks/study notes: unlike many SoC files, this is one global space rather than per-bank domains; `RESET_COUNT` is ABI-significant and should stay aligned with the highest enumerated ID plus one.
