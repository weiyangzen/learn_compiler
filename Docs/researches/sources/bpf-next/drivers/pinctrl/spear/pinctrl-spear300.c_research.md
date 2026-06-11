# Research: sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear300.c

Source group: `group-003059-502c3b2678d1`
Grouped report: `Docs/researches/groups/group-003059-502c3b2678d1_research.md`

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear300.c`
- Purpose: SPEAr300 pinmux driver built around explicit board/application “modes” rather than only independent peripheral groups. `MODE_CONFIG_REG` selects one of several product configurations, and individual groups are gated by mode masks.
- Important symbols/config: `spear_pmx_mode` objects map names like `NAND_MODE`, `PHOTO_FRAME_MODE`, `ATA_PABX_I2S_MODE`, `CAMU_LCD_MODE` to `MODE_CONFIG_REG` values; each pingroup’s `spear_modemux` carries a `.modes` bitmap plus mux register writes in `PMX_CONFIG_REG`.
- Dependencies/integration: Includes `pinctrl-spear3xx.h`, reuses `SPEAR3XX_COMMON_PINGROUPS/FUNCTIONS`, fills the shared `spear3xx_machdata`, enables `modes_supported`, initializes base register addressing with `pmx_init_addr()`, then calls `spear_pinctrl_probe()`.
- Risks/study notes: This file is mode-heavy; the same mux register can mean different things depending on selected mode. There is a visible group-name mismatch: `i2c_clk_pingroup.name` is `"i2c_clk_grp_grp"` but `i2c_grps[]` references `"i2c_clk_grp"`, which would break the function-to-group linkage if consumed literally.
