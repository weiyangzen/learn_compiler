# Research: sources/bpf-next/drivers/pinctrl/starfive/Makefile

Source group: `group-003060-a364e7933454`
Grouped report: `Docs/researches/groups/group-003060-a364e7933454_research.md`

## `sources/bpf-next/drivers/pinctrl/starfive/Makefile`
- Simple object selection file wiring Kconfig symbols to concrete driver objects.
- `pinctrl-starfive-jh7100.o` is built directly from `CONFIG_PINCTRL_STARFIVE_JH7100`.
- JH7110 is split into common code `pinctrl-starfive-jh7110.o` plus controller-specific frontends `...-sys.o` and `...-aon.o`, all selected independently by config.
- Integration role: expresses the code layering visible in source: shared JH7110 core plus per-controller wrappers.
- Risk/study note: any new JH7110 controller variant must link the common `pinctrl-starfive-jh7110.o` object or probe symbols such as `jh7110_pinctrl_probe` will be missing.
