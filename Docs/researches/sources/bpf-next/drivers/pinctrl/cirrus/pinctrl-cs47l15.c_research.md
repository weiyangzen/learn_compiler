# Research: sources/bpf-next/drivers/pinctrl/cirrus/pinctrl-cs47l15.c

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/cirrus/pinctrl-cs47l15.c`
Purpose: CS47L15-specific static group map consumed by the shared Madera core. Important symbols: pin arrays for `aif1`, `aif2`, `aif3`, and `pdmspk1`; exported `cs47l15_pin_chip` sets `n_pins = CS47L15_NUM_GPIOS` and points to those groups. Integration role: supplies the chip-specific alternate-function group topology selected in `pinctrl-madera-core.c`. Study notes: no logic lives here; the file is pure data describing which GPIO indices form each alternate-function block.
