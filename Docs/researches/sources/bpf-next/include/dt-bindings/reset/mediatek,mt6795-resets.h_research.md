# Research: sources/bpf-next/include/dt-bindings/reset/mediatek,mt6795-resets.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/mediatek,mt6795-resets.h`
Purpose: MT6795 reset IDs across INFRACFG, MMSYS, PERICFG, and TOPRGU. Important symbols: subsystem-specific reset enums grouped by controller, including `SW_RST_NUM`. Dependencies: none. Integration: DTS must use the correct provider/controller with the matching sub-namespace. Risks/study: multiple namespaces restart at zero inside one header.
