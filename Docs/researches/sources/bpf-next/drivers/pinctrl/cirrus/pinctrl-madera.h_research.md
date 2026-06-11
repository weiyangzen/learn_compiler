# Research: sources/bpf-next/drivers/pinctrl/cirrus/pinctrl-madera.h

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/cirrus/pinctrl-madera.h`
Purpose: Shared type definitions between the Madera core and per-chip static group files. Important symbols: `struct madera_pin_groups`, `struct madera_pin_chip`, `struct madera_pin_private`, plus extern declarations for each chip table. Integration role: minimal internal header forming the ABI of the Madera pinctrl subsystem inside this directory. Study notes: `madera_pin_private` only stores `madera`, selected chip table, device, and enabled pinctrl handle; all per-function behavior stays in the core.
