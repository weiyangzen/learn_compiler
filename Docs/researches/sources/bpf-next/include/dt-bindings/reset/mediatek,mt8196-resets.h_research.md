# Research: sources/bpf-next/include/dt-bindings/reset/mediatek,mt8196-resets.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/mediatek,mt8196-resets.h`
Purpose: MT8196 reset IDs for PCIe external PHY blocks and UFS. Important symbols: `PEXTP0`, `PEXTP1`, and `UFSAO` reset lines. Dependencies: none. Integration: DTS reset consumers use controller-local IDs on those dedicated providers. Risks/study: multiple namespaces restart at zero, so provider scoping is mandatory.
