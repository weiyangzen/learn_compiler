# Research: sources/bpf-next/include/dt-bindings/clock/qcom,nord-negcc.h

Source group: `group-003726-06176211280f`
Grouped report: `Docs/researches/groups/group-003726-06176211280f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/qcom,nord-negcc.h`
Purpose: Nord NE_GCC binding for another SoC partition handling USB, UFS, SDCC4, QUP wrap2, and a secondary GPU block. Integration-wise it looks like a region-specific GCC split, with its own clocks, resets, and GDSCs that DTS consumers must bind to the correct provider. Risk: many USB/UFS clocks differ only by PRIM/SEC or HW_CTL suffixes.
