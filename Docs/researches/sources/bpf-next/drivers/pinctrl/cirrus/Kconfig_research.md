# Research: sources/bpf-next/drivers/pinctrl/cirrus/Kconfig

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/cirrus/Kconfig`
Purpose: Kconfig for Cirrus Logic pinctrl drivers across CS42L43, Lochnagar, and Madera codec families. Important configuration: visible tristates `PINCTRL_CS42L43` and `PINCTRL_LOCHNAGAR`; hidden `PINCTRL_MADERA` plus per-chip booleans `PINCTRL_CS47L15/35/85/90/92`; dependencies pull in `GPIOLIB`, `PINMUX`, and generic pinconf as needed. Integration role: controls which codec-specific group tables are compiled into the shared Madera pinctrl module. Study notes: `PINCTRL_MADERA` is selected elsewhere by the MFD layer, so this directory is tightly coupled to Cirrus MFD configuration.
