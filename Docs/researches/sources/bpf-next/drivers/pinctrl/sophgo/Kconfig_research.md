# Research: sources/bpf-next/drivers/pinctrl/sophgo/Kconfig

Source group: `group-003057-a1671439f6aa`
Grouped report: `Docs/researches/groups/group-003057-a1671439f6aa_research.md`

## `sources/bpf-next/drivers/pinctrl/sophgo/Kconfig`
- Purpose: Kconfig surface for Sophgo pinctrl support, separating common framework enablement from SoC-family-specific modules.
- Important symbols: `PINCTRL_SOPHGO_COMMON` builds the shared library and selects generic pinctrl/pinmux/pinconf helpers; `PINCTRL_SOPHGO_CV18XX_OPS` and `PINCTRL_SOPHGO_SG2042_OPS` are internal bool feature gates for family-specific operation sets.
- SoC entries: `PINCTRL_SOPHGO_CV1800B`, `CV1812H`, `SG2000`, `SG2002`, `SG2042`, and `SG2044` are `tristate`, depend on `ARCH_SOPHGO || COMPILE_TEST` and `OF`, and each selects `PINCTRL_SOPHGO_COMMON` plus the relevant ops family.
- Integration role: this file controls which object files from `drivers/pinctrl/sophgo/Makefile` get linked and ensures common code is present whenever a concrete Sophgo driver is enabled.
- Risks and study notes: ops-family symbols are silent bools, so feature composition is indirect; adding a new SoC requires wiring both its top-level config and the right shared ops selector.
