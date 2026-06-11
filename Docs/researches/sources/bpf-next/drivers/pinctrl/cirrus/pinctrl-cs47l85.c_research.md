# Research: sources/bpf-next/drivers/pinctrl/cirrus/pinctrl-cs47l85.c

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/cirrus/pinctrl-cs47l85.c`
Purpose: CS47L85/WM1840-specific Madera pin-group table. Important symbols: groups for `mif1/2/3`, `aif1/2/3/4`, `dmic4/5/6`, and `pdmspk1/2`; exported `cs47l85_pin_chip`. Integration role: enables the Madera core to expose the broader mux surface of the larger codec. Study notes: speaker groups are noncontiguous pin pairs, so group membership matters more than simple range assumptions.
