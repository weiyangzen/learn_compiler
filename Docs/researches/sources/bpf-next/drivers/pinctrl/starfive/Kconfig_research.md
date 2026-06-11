# Research: sources/bpf-next/drivers/pinctrl/starfive/Kconfig

Source group: `group-003060-a364e7933454`
Grouped report: `Docs/researches/groups/group-003060-a364e7933454_research.md`

## `sources/bpf-next/drivers/pinctrl/starfive/Kconfig`
- Build-time entry points for StarFive pinctrl/GPIO drivers.
- `PINCTRL_STARFIVE_JH7100` is the standalone JH7100 driver and directly selects generic pinctrl, pinmux, pinconf, and gpiolib support.
- `PINCTRL_STARFIVE_JH7110` is an internal bool umbrella selected by the public `JH7110_SYS` and `JH7110_AON` tristates, ensuring both variants share common infrastructure requirements.
- Public configs depend on `SOC_STARFIVE || COMPILE_TEST` plus `OF`; defaults track `SOC_STARFIVE`.
- Integration role: controls which platform drivers from `drivers/pinctrl/starfive/` get built and which common subsystems are pulled in.
- Risks: the JH7110 split means enabling only the umbrella symbol is not enough; usable modules are `..._SYS` and/or `..._AON`.
