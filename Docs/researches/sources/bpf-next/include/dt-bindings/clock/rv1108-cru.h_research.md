# Research: sources/bpf-next/include/dt-bindings/clock/rv1108-cru.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/rv1108-cru.h`
Older RV1108 binding with clocks, `CLK_NR_CLKS`, and a full reset table. It follows classic Rockchip grouping (`PLL`, `SCLK`, `ACLK`, `PCLK`, `HCLK`, resets), but the reset block shows visible conflicts/typos, including overlapping values like `SRST_UTMI1` and `ARST_VIO0_NIU` both `102`, and broken `VIP*` numbering later in the file.
