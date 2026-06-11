# Research: sources/bpf-next/drivers/pinctrl/berlin/Makefile

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/berlin/Makefile`
Purpose: Build wiring for Berlin-family pinctrl objects. Important configuration: always builds `berlin.o`; SoC objects are conditionally linked by their Kconfig symbols; `pinctrl-as370.o` is part of the same directory despite Synaptics branding because it reuses Berlin core abstractions. Integration role: defines the object split between generic core and SoC data tables. Study notes: there is no standalone module aggregation logic here; each SoC driver directly depends on the common `berlin.o`.
