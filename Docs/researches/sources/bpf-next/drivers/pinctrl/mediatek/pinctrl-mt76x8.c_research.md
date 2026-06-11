# Research: sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt76x8.c

Source group: `group-003003-212a4fa57ab1`
Grouped report: `Docs/researches/groups/group-003003-212a4fa57ab1_research.md`

## `sources/bpf-next/drivers/pinctrl/mediatek/pinctrl-mt76x8.c`
- Purpose: older MTMIPS-style pinmux driver for MT76x8/related Ralink compatibles; unlike the Moore drivers, it configures coarse GPIO mode fields rather than per-pin register calculators.
- Important symbols/configuration: the `MT76X8_GPIO_MODE_*` constants identify 2-bit mode selectors in a GPIO mode register; each `mtmips_pmx_func` array enumerates alternate functions for one selector (`FUNC(name, muxval, first_pin, width)`); `mt76x8_pinmux_data[]` packages those into `mtmips_pmx_group` entries via `GRP`/`GRP_G`; probe calls `mtmips_pinctrl_init()`.
- Dependencies: includes Linux module/platform/OF headers plus `pinctrl-mtmips.h`; matches `"ralink,mt76x8-pinctrl"`, `"ralink,mt7620-pinctrl"`, and `"ralink,rt2880-pinmux"`; uses `core_initcall_sync()` and exports the OF table with `MODULE_DEVICE_TABLE`.
- Integration role: provides the legacy Ralink pinmux mapping used by DT on these MIPS SoCs; each group directly corresponds to a mode field, not a rich pinconf database.
- Risks: all mux routing is encoded by hard-coded field offsets and pin spans, so any selector-value mistake affects an entire group. Group names such as `"spi cs1"` contain spaces, which makes DT naming less uniform than the MediaTek Moore drivers. The broad compatible list means the same driver text serves multiple compatibles, but the file itself does not show variant-specific pruning.
- Study notes: this is the outlier in the set. There are no per-pin descriptors, no EINT metadata, and no generic `mtk_pin_soc` structure; the abstraction level is much lower and more register-selector oriented.
