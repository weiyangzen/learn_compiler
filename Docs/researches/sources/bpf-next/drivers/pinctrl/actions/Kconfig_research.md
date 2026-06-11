# Research: sources/bpf-next/drivers/pinctrl/actions/Kconfig

Source group: `group-002991-4bd893d41e1e`
Grouped report: `Docs/researches/groups/group-002991-4bd893d41e1e_research.md`

## `sources/bpf-next/drivers/pinctrl/actions/Kconfig`
- Purpose: Actions Semi OWL-family pinctrl Kconfig layer.
- Key configuration: base `PINCTRL_OWL` symbol selects pinmux/pinconf/gpiolib pieces, while SoC-specific `PINCTRL_S500`, `PINCTRL_S700`, and `PINCTRL_S900` depend on `PINCTRL_OWL` plus architecture/`COMPILE_TEST`.
- Integration/risk/study notes: this is hierarchical Kconfig: SoC drivers cannot exist without the common OWL layer. The symbols are `bool`, so they are always built-in when enabled, not modular.
