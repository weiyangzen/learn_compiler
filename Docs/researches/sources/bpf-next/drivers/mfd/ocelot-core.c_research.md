# Research: sources/bpf-next/drivers/mfd/ocelot-core.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/ocelot-core.c`
- Bus-agnostic core for externally controlled Microsemi Ocelot switch chips: defines the switch’s resource map, provides `ocelot_chip_reset()` through the GCB regmap, opportunistically creates named regmaps for child resource windows, and registers pinctrl/sgpio/MIIM/serdes/switch children.
- Integration depends on a transport-specific provider filling `struct ocelot_ddata` with at least `gcb_regmap` and any existing region regmaps. Study notes: the resource layout is hardcoded to the VSC7512 family, and child matching uses OF compatibility plus optional `of_reg` matching for duplicated `ocelot-miim` nodes.
