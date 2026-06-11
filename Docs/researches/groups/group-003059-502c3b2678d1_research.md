## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear1310.c`
- Purpose: SoC-specific SPEAr1310 pinmux description. It enumerates pins, register bitfields, `spear_pingroup`/`spear_function` objects for many peripherals, then exposes them through `spear1310_machdata` to `spear_pinctrl_probe()`.
- Important symbols/config: `PAD_FUNCTION_EN_{0,1,2}` and `PAD_DIRECTION_SEL_{0,1,2}` drive most mux state; `PERIP_CFG` selects shared MCIF mode (`sdhci`/`cf`/`xd`); `PCIE_SATA_CFG` switches fixed-part PCIe/SATA lanes; grouped masks like `PMX_GMII_MASK`, `PMX_NAND8BIT_*`, `PMX_RGMII_REG*` encode cross-register conflicts.
- Dependencies/integration: Depends on generic SPEAr pinctrl types/macros from `pinctrl-spear.h`; registers as `st,spear1310-pinmux`; `modes_supported = false`, so routing is expressed purely as mux register programs plus optional GPIO pingroups built with `DEFINE_2_MUXREG`/`GPIO_PINGROUP`.
- Risks/study notes: This file is largely table-driven, so naming integrity matters. Visible hazards include `i2c3_unction` typo, `touch_xy` GPIO metadata using `PAD_FUNCTION_EN_1` while the actual function uses `PAD_FUNCTION_EN_2`, and several “disable competing function” groups where `.val = 0` means enabling the target by clearing another function’s bit. PCIe/SATA pingroups also have no explicit `.pins`, indicating logical/fixed-part muxes rather than ordinary pad groups.

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear1340.c`
- Purpose: SPEAr1340 pinmux driver with a more complex two-level mux model: first select GPIO vs peripheral (`PAD_FUNCTION_EN_*`), then select primary vs alternate peripheral (`PAD_SHARED_IP_EN_*`), plus side registers for GMAC, MCIF, SPDIF, and PCIe/SATA.
- Important symbols/config: `pads_as_gpio_*` resets first-level mux state; `PAD_SHARED_IP_EN_1/2` controls shared-function arbitration (`KBD_ROW_COL_MASK`, `CAM*`, `MCIF_MASK`, `ARM_TRACE_MASK`, `MIPHY_DBG_MASK`); `GMAC_CLK_CFG` selects GMII/RGMII/RMII/SGMII; `PERIP_CFG` chooses MCIF backend and SPDIF/I2S options.
- Dependencies/integration: Uses `pinctrl-spear.h` data structures and `spear_pinctrl_probe()`, matched by `st,spear1340-pinmux`. Unlike spear1310, it provides `gpio_request_endisable()` in machdata instead of a static GPIO pingroup table, so GPIO handoff is computed dynamically from pin number.
- Risks/study notes: `gpio_request_endisable()` computes register spacing with `sizeof(int *)`; these hardware registers are defined at 4-byte offsets, so pointer-size arithmetic is a visible portability risk. `pads_as_gpio_pingroup` clears all first-level mux registers but advertises only four pins, so treat it as a global state-reset helper rather than a normal pad group. Much of the file’s behavior comes from shared-IP conflicts, so read `PAD_SHARED_IP_EN_*` together with the function group using it.

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear300.c`
- Purpose: SPEAr300 pinmux driver built around explicit board/application “modes” rather than only independent peripheral groups. `MODE_CONFIG_REG` selects one of several product configurations, and individual groups are gated by mode masks.
- Important symbols/config: `spear_pmx_mode` objects map names like `NAND_MODE`, `PHOTO_FRAME_MODE`, `ATA_PABX_I2S_MODE`, `CAMU_LCD_MODE` to `MODE_CONFIG_REG` values; each pingroup’s `spear_modemux` carries a `.modes` bitmap plus mux register writes in `PMX_CONFIG_REG`.
- Dependencies/integration: Includes `pinctrl-spear3xx.h`, reuses `SPEAR3XX_COMMON_PINGROUPS/FUNCTIONS`, fills the shared `spear3xx_machdata`, enables `modes_supported`, initializes base register addressing with `pmx_init_addr()`, then calls `spear_pinctrl_probe()`.
- Risks/study notes: This file is mode-heavy; the same mux register can mean different things depending on selected mode. There is a visible group-name mismatch: `i2c_clk_pingroup.name` is `"i2c_clk_grp_grp"` but `i2c_grps[]` references `"i2c_clk_grp"`, which would break the function-to-group linkage if consumed literally.

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear310.c`
- Purpose: SPEAr310 pinmux tables layered on top of the common SPEAr3xx definitions, adding EMI chip selects, extra UARTs, FSMC, RS485, and TDM routing through a single `PMX_CONFIG_REG`.
- Important symbols/config: Each group is simple: a pin list plus one `spear_muxreg` clearing the conflicting function mask (`PMX_FIRDA_MASK`, `PMX_TIMER_0_1_MASK`, `PMX_UART0_MODEM_MASK`, `PMX_SSP_CS_MASK`, `PMX_MII_MASK`). No separate mode matrix is used.
- Dependencies/integration: Reuses `spear3xx_machdata`, `SPEAR3XX_COMMON_*`, and the common GPIO pingroups from `pinctrl-spear3xx.c`; probe updates the shared machdata arrays, calls `pmx_init_addr()` and `pmx_init_gpio_pingroup_addr()`, sets `modes_supported = false`, then delegates to `spear_pinctrl_probe()`.
- Risks/study notes: The data is straightforward, but two function/group name mismatches are visible: `rs485_0_grps[] = { "rs485_0" }` and `rs485_1_grps[] = { "rs485_1" }` do not match pingroup names `"rs485_0_grp"`/`"rs485_1_grp"`. That is the main thing to verify if tracing non-working function lookup.

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear320.c`
- Purpose: SPEAr320 pinmux driver for the most complex SPEAr3xx variant here. It mixes global operating modes (`AUTO_NET_*`, `AUTO_EXP_MODE`, `SMALL_PRINTERS_MODE`, `EXTENDED_MODE`) with a large second-stage per-pad selector matrix (`IP_SEL_PAD_*`, `IP_SEL_MIX_PAD_REG`, `EXT_CTRL_REG`).
- Important symbols/config: `spear320_pmx_modes[]` programs `MODE_CONFIG_REG`/`MODE_EXT_CONFIG_REG`; extended muxing uses dense per-pad encodings such as `PMX_UART3_PL_94_95_VAL`, port selectors such as `PMX_UART3_PORT_SEL_MASK`, and MAC/FSMC control in `EXT_CTRL_REG`. Many functions expose multiple alternative pingroups, each with its own `spear_modemux` sequence.
- Dependencies/integration: Builds on `pinctrl-spear3xx.h` common groups/functions and shared `spear3xx_machdata`; probe enables mode support, installs mode tables, initializes base/gpio addresses, and uses the generic SPEAr pinctrl core for registration.
- Risks/study notes: This file is highly data-sensitive. Visible hazards include `uart1_modem_ext_2_to_7_muxreg` masking only `PMX_PL_2_3_MASK | PMX_PL_6_7_MASK` while its `.val` also includes `PMX_UART1_ENH_PL_4_5_VAL`, and `pwm0_1_pins` ordering not matching the later pingroup names (`"pwm0_1_pin_8_9_grp"` is backed by `{37, 38}`, while `"pwm0_1_pin_30_31_grp"` is backed by `{8, 9}`). When studying behavior, follow both the pin array and the exact group object, not just the group name.

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear3xx.c`
- Purpose: Common SPEAr3xx pinctrl data shared by spear300/310/320. It defines the base pin list, reusable pingroups/functions for FirDA, I2C0, SSP, MII, GPIO0 pins, UART0, timer blocks, and the shared `spear3xx_machdata`.
- Important symbols/config: Every common function is a tiny table: pins, one `spear_muxreg` with `.reg = -1` and a `PMX_*` bitmask, one `spear_modemux` with `.modes = ~0`, then exported `struct spear_pingroup`/`struct spear_function`. `DEFINE_MUXREG`/`GPIO_PINGROUP` generate GPIO-side metadata for the common groups.
- Dependencies/integration: Depends on `pinctrl-spear3xx.h` for bit definitions and on the generic SPEAr core via `pinctrl-spear.h`. Variant drivers mutate `spear3xx_machdata` in probe to install their own group/function arrays and initialize actual register offsets with `pmx_init_addr()`.
- Risks/study notes: `.reg = -1` is intentional placeholder data that only becomes usable after the variant driver rebases addresses. This shared file is the source of `SPEAR3XX_COMMON_PINGROUPS/FUNCTIONS`, so any naming mismatch here propagates into all SPEAr3xx variants.

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear3xx.h`
- Purpose: Shared SPEAr3xx header defining the primary PMX bit assignments and exporting the common pingroup/function objects plus the shared machdata instance.
- Important symbols/config: `PMX_*_MASK` defines the legacy single-register mux bit layout (`PMX_PWM_MASK` through `PMX_TIMER_0_1_MASK`); `SPEAR3XX_COMMON_PINGROUPS` and `SPEAR3XX_COMMON_FUNCTIONS` are convenience macros used by spear300/310/320 to splice the common objects into their own tables.
- Dependencies/integration: Includes `pinctrl-spear.h` for the core data types; variant `.c` files depend on the extern group/function declarations and on `spear3xx_machdata`.
- Risks/study notes: This header is small but structurally important: common-array macro order determines manifest order inside each variant’s group/function table, and the bit definitions must stay aligned with the shared register programming in `pinctrl-spear3xx.c`.

## `sources/bpf-next/drivers/pinctrl/sprd/Kconfig`
- Purpose: Kconfig entry point for Spreadtrum pinctrl drivers in this subtree.
- Important symbols/config: `PINCTRL_SPRD` is the common tristate enabling `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, and `GENERIC_PINMUX_FUNCTIONS`; `PINCTRL_SPRD_SC9860` is the only visible SoC-specific option here, gated by `OF` and `ARCH_SPRD || COMPILE_TEST`.
- Dependencies/integration: Controls whether `drivers/pinctrl/sprd/Makefile` emits `pinctrl-sprd.o` and `pinctrl-sprd-sc9860.o`.
- Risks/study notes: Minimal configuration surface; no defaults or hidden selects beyond the standard pinctrl helpers.

## `sources/bpf-next/drivers/pinctrl/sprd/Makefile`
- Purpose: Build glue for Spreadtrum pinctrl objects.
- Important symbols/config: `obj-$(CONFIG_PINCTRL_SPRD)` builds the common core object `pinctrl-sprd.o`; `obj-$(CONFIG_PINCTRL_SPRD_SC9860)` adds the SoC-specific `pinctrl-sprd-sc9860.o`.
- Dependencies/integration: Directly mirrors the Kconfig symbols in the same directory.
- Risks/study notes: No conditional composition beyond the two config symbols; useful as the quickest map from Kconfig enablement to compiled objects.
