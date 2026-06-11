# Research: sources/bpf-next/include/dt-bindings/power/mediatek,mt8196-power.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/mediatek,mt8196-power.h`
Purpose: MT8196 power-domain IDs across several controller namespaces. Important symbols: direct-control SCPSYS domains, HW-voter SCPSYS domains, and MMPC HW-voter multimedia domains. Dependencies: none. Integration: DTS and drivers must use the right namespace per power provider instance. Risks/study: multiple sections restart numbering at zero, so controller scoping is essential.
