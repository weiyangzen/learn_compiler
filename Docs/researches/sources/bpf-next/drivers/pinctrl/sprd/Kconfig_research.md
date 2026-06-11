# Research: sources/bpf-next/drivers/pinctrl/sprd/Kconfig

Source group: `group-003059-502c3b2678d1`
Grouped report: `Docs/researches/groups/group-003059-502c3b2678d1_research.md`

## `sources/bpf-next/drivers/pinctrl/sprd/Kconfig`
- Purpose: Kconfig entry point for Spreadtrum pinctrl drivers in this subtree.
- Important symbols/config: `PINCTRL_SPRD` is the common tristate enabling `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, and `GENERIC_PINMUX_FUNCTIONS`; `PINCTRL_SPRD_SC9860` is the only visible SoC-specific option here, gated by `OF` and `ARCH_SPRD || COMPILE_TEST`.
- Dependencies/integration: Controls whether `drivers/pinctrl/sprd/Makefile` emits `pinctrl-sprd.o` and `pinctrl-sprd-sc9860.o`.
- Risks/study notes: Minimal configuration surface; no defaults or hidden selects beyond the standard pinctrl helpers.
