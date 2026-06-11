# Research: sources/bpf-next/drivers/pinctrl/mediatek/Makefile

Source group: `group-003001-ebe4b3ac3547`
Grouped report: `Docs/researches/groups/group-003001-ebe4b3ac3547_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/Makefile`
- Purpose: maps Kconfig symbols to core and SoC object files.
- Important symbols/configuration: shared objects (`mtk-eint.o`, `pinctrl-mtk-common*.o`, `pinctrl-moore.o`, `pinctrl-paris.o`) and all per-SoC drivers.
- Dependencies/integration: this is the build-time join point between Kconfig enablement and compilation.
- Risks/study notes: correctness here is mainly symbol/object alignment; `CONFIG_PINCTRL_MT8189` formatting is visibly misaligned but functionally equivalent.
