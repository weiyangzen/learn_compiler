# Research: sources/bpf-next/drivers/pinctrl/cirrus/Makefile

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/cirrus/Makefile`
Purpose: Build rules for Cirrus pinctrl drivers. Important configuration: standalone objects for `pinctrl-cs42l43.o` and `pinctrl-lochnagar.o`; `pinctrl-madera.o` is a composite object with mandatory `pinctrl-madera-core.o` plus chip-specific group-table objects conditionally appended when their booleans are `y`. Integration role: turns per-chip static tables into a single Madera module. Risks/study notes: the `ifeq(...,y)` pattern means chip table objects are only linked for built-in selections, not modules independently.
