# Research: sources/bpf-next/drivers/input/keyboard/mtk-pmic-keys.c

Source group: `group-002019-b4d48174d74e`
Grouped report: `Docs/researches/groups/group-002019-b4d48174d74e_research.md`

## `sources/bpf-next/drivers/input/keyboard/mtk-pmic-keys.c`
- Purpose: PMIC-resident key driver for various MediaTek PMICs, typically power/home keys plus optional long-press reset configuration.
- Important symbols/config: SoC-specific register descriptions in `struct mtk_pmic_regs`; per-key metadata in `mtk_pmic_keys_info`; shared threaded handler reads debounce/status register and infers `pressed = !key_deb`; `mtk_pmic_keys_lp_reset_setup()` programs long-press reset mode and timeout from DT.
- Dependencies/integration: child platform device of MT6397-family MFD, regmap access, per-key child nodes with `linux,keycodes`, IRQ names (`powerkey`, `homekey`, optionally `_r` release IRQs), input core, wake IRQ suspend/resume.
- Risks/study notes: `mt6357_regs` homekey `rst_en_mask` is initialized to `MTK_PMIC_HOMEKEY_INDEX`, which looks inconsistent with other chips and may be intentional or a bug; driver assumes child-node order matches PWRKEY then HOMEKEY register slots.
