# Research: sources/bpf-next/include/dt-bindings/clock/mediatek,mt6735-topckgen.h

Source group: `group-003722-e963fc53d0f4`
Grouped report: `Docs/researches/groups/group-003722-e963fc53d0f4_research.md`

## `sources/bpf-next/include/dt-bindings/clock/mediatek,mt6735-topckgen.h`
MT6735 TOPCKGEN is the central mux/divider and derived-clock header, exposing fixed derived PLL branches, then selector IDs for almost every major clock domain. Integration depends on combining it with APMIXEDSYS and subsystem gate headers; study should separate “derived fixed outputs” (`SYSPLL*`, `UNIVPLL*`, etc.) from the later `*_SEL` mux controls.
