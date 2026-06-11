# Research: sources/bpf-next/drivers/clk/mediatek/clk-cpumux.h

Source group: `group-001107-f3fda6fc1c92`
Grouped report: `Docs/researches/groups/group-001107-f3fda6fc1c92_research.md`

## `sources/bpf-next/drivers/clk/mediatek/clk-cpumux.h`
Thin public header exposing only the cpumux batch register/unregister APIs and forward declarations for the relevant CCF/device-tree types. Its role is interface definition for SoC clock drivers such as MT2701; study note: the actual semantics come from `struct mtk_composite` in other headers, not from this file.
