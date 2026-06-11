# Research: sources/bpf-next/drivers/pinctrl/mediatek/Kconfig

Source group: `group-003001-ebe4b3ac3547`
Grouped report: `Docs/researches/groups/group-003001-ebe4b3ac3547_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/Kconfig`
- Purpose: Kconfig menu defining MediaTek/Airoha pinctrl cores, EINT support, and SoC-specific driver selection.
- Important symbols/configuration: shared backends `PINCTRL_MTK`, `PINCTRL_MTK_V2`, `PINCTRL_MTK_MOORE`, `PINCTRL_MTK_PARIS`, `PINCTRL_MTK_MTMIPS`, plus `EINT_MTK` and many SoC `PINCTRL_*` options.
- Dependencies/integration: encodes arch/OF gating and `select` chains into GPIO, pinmux, pinconf, IRQ domain, regmap MMIO, and EINT support; Makefile object selection mirrors these symbols.
- Risks/study notes: `EINT_MTK` defaults depend on which backend is enabled; indentation for `PINCTRL_MT8189` is inconsistent with surrounding entries, but semantics are still readable.
