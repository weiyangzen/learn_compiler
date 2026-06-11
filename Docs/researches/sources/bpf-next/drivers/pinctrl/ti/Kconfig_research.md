# Research: sources/bpf-next/drivers/pinctrl/ti/Kconfig

Source group: `group-003067-d6104c02186e`
Grouped report: `Docs/researches/groups/group-003067-d6104c02186e_research.md`

## `sources/bpf-next/drivers/pinctrl/ti/Kconfig`
- Purpose: Adds the build-time option for TI’s IODelay pin configuration driver.
- Important symbols/configuration: `config PINCTRL_TI_IODELAY`, `tristate`, dependency on `OF` and `SOC_DRA7XX || COMPILE_TEST`, and selects `GENERIC_PINCTRL_GROUPS`, `GENERIC_PINMUX_FUNCTIONS`, `GENERIC_PINCONF`, `REGMAP_MMIO`.
- Dependencies: Device tree support is mandatory; the implementation is targeted at DRA7-class SoCs but can be compile-tested elsewhere.
- Integration role: Gates compilation of `pinctrl-ti-iodelay.o` and ensures the generic pinctrl helper infrastructure and regmap MMIO support are present.
- Risks: The Kconfig entry only advertises DRA7 usage; if the source later grows more SoC variants, this help/dependency text must stay aligned.
- Study notes: The `GENERIC_PINMUX_FUNCTIONS` select is notable because the implementation is pinconf-focused and does not define pinmux ops; it still relies on generic pinctrl group infrastructure.
