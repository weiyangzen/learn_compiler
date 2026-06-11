# Research: sources/bpf-next/include/dt-bindings/clock/nxp,imx94-clock.h

Source group: `group-003724-13de8820544c`
Grouped report: `Docs/researches/groups/group-003724-13de8820544c_research.md`

## `sources/bpf-next/include/dt-bindings/clock/nxp,imx94-clock.h`
Purpose: minimal DT clock binding header for i.MX94 display mix. It exposes only two IDs, one selector (`IMX94_CLK_DISPMIX_CLK_SEL`) and one gate (`IMX94_CLK_DISPMIX_LVDS_CLK_GATE`), both numbered `0` in separate logical groups, implying different provider cells or subdomains rather than one flat namespace. Integration depends on the corresponding i.MX94 clock provider interpreting the group context correctly. Risk/study note: extremely small surface suggests early or partial binding coverage; reusing `0` across groups is safe only if the driver separates these tables.
