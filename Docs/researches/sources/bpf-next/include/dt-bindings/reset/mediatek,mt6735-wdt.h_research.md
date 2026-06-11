# Research: sources/bpf-next/include/dt-bindings/reset/mediatek,mt6735-wdt.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/mediatek,mt6735-wdt.h`
Purpose: MT6735 TOPRGU reset IDs. Important symbols: MM, MFG, VENC, VDEC, IMG, MD, CONN, C2K resets, and `RST_NUM`. Dependencies: none. Integration: DTS/drivers can request top reset-generator software resets using these IDs. Risks/study: `RST_NUM` is count-like, while IDs themselves are sparse and not zero-based for all blocks.
