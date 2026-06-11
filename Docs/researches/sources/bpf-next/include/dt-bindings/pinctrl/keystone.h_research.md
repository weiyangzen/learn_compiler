# Research: sources/bpf-next/include/dt-bindings/pinctrl/keystone.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/keystone.h`
Purpose: Keystone pinctrl mux/pad constants and offset helpers. Important symbols: `MUX_MODE0..5`, buffer-class selectors, pull config bits, `KEYSTONE_IOPAD_OFFSET(pa, offset)`, and `K2G_CORE_IOPAD(pa)`. Dependencies/integration: used by TI Keystone/K2G DTS pinmux entries. Risks/study notes: offset helpers convert absolute padconf addresses into controller-relative offsets, so passing an already-relative offset would double-apply the subtraction.
