## `sources/bpf-next/drivers/clk/clk-gate.c`
- Purpose: generic Common Clock Framework gate clock backed by one MMIO bit; rate and parent are inherited, only enable/disable is implemented.
- Key symbols: `clk_gate_readl/writel()` handle endianness; `clk_gate_endisable()` implements normal, inverted (`CLK_GATE_SET_TO_DISABLE`), and hiword-mask (`CLK_GATE_HIWORD_MASK`) programming; `clk_gate_is_enabled()` mirrors the same inversion logic.
- Integration: exports `clk_gate_ops` plus registration helpers (`__clk_hw_register_gate`, `clk_register_gate`, devm variant) used by SoC-specific drivers.
- Risks/study notes: hiword mode rejects `bit_idx > 15`; lockless path uses only lockdep annotations (`__acquire/__release`), so callers must ensure serialization if a real lock is omitted.

## `sources/bpf-next/drivers/clk/clk-gate_test.c`
- Purpose: KUnit coverage for generic gate registration, parent hookup, enable/disable semantics, inverted gates, hiword-mask writes, and `is_enabled`.
- Key symbols: `clk_gate_test_context` fakes an MMIO register with `fake_reg`; suites are split by behavior (`register`, normal gate, inverted gate, hiword, `is_enabled`).
- Integration: validates the exported helper APIs (`clk_hw_register_gate*`, fixed-rate parent helpers, `clk_prepare_enable`, `clk_disable_unprepare`) rather than internal functions.
- Risks/study notes: tests are narrow and synthetic; they do not exercise locking, big-endian accesses, or device-tree registration paths.

## `sources/bpf-next/drivers/clk/clk-gemini.c`
- Purpose: clock and reset controller for Cortina Gemini, with early DT clock bootstrap and later platform-driver registration of leaf clocks/reset controller.
- Key symbols: `gemini_cc_init()` creates the early tree (`xtal`, `vco`, `ahb`, `apb`) and seeds `gemini_clk_data` with `-EPROBE_DEFER`; `gemini_clk_probe()` fills CPU/security/gate/PCI/UART/TVC clocks and registers resets; `gemini_pci_clk_ops` is a custom rate+gate clock.
- Integration: depends on `syscon`/`regmap`, `clk_hw_onecell_data`, reset-controller core, and DT bindings for clock/reset IDs.
- Risks/study notes: `gemini_pci_set_rate()` and `gemini_pci_enable()` use `regmap_update_bits()` with a zero mask in one branch, which looks like a real no-op bug; the comment says security clock derives from APB, but code parents `secdiv` to `"ahb"`; TVC handling explicitly hardcodes 27 MHz despite reading a divider.

## `sources/bpf-next/drivers/clk/clk-gpio.c`
- Purpose: GPIO-controlled gate/mux clocks and a separate “gated fixed clock” combining optional regulator control with optional GPIO control.
- Key symbols: `clk_gpio` and `clk_gated_fixed`; separate ops for sleeping vs non-sleeping GPIOs; `gpio_clk_driver_probe()` distinguishes `"gpio-mux-clock"` vs `"gpio-gate-clock"`; `clk_gated_fixed_probe()` registers a root fixed-rate clock.
- Integration: uses descriptor-based GPIO, optional regulator, OF/fwnode properties, and devm clock/provider helpers.
- Risks/study notes: mux mode hard-requires exactly 2 parents; `clk_register_gpio()` hardcodes parent-data indices 0/1; `gpiod_cansleep(clk->clk_gpio.gpiod)` on the optional fixed-clock GPIO path is worth checking because the GPIO may be absent.

## `sources/bpf-next/drivers/clk/clk-hi655x.c`
- Purpose: tiny PMIC clock provider exposing one 32.768 kHz output controlled through the Hi655x parent MFD regmap.
- Key symbols: `hi655x_clk_enable()` toggles `HI655X_CLK_SET`; ops implement prepare/unprepare/is_prepared/recalc only; probe gets the parent `hi655x_pmic` from `pdev->dev.parent`.
- Integration: devm clock registration plus OF provider, tied to the Hi655x MFD driver.
- Risks/study notes: `hi655x_clk_is_prepared()` returns `val & HI655X_CLK_BASE`, which appears inconsistent with the enable bit constant `HI655X_CLK_SET` and is likely a bug.

## `sources/bpf-next/drivers/clk/clk-highbank.c`
- Purpose: early DT clock registration for Calxeda Highbank PLL, A9 peripheral/bus, and peripheral divider clocks.
- Key symbols: `clk_pll_*` manages lock/reset/bypass sequencing; `clk_pll_calc()` and `clk_pll_set_rate()` compute/program `DIVF/DIVQ`; `hb_clk_init()` maps the system-register block and registers one `hb_clk` per DT node.
- Integration: pure early-boot `CLK_OF_DECLARE` driver using raw MMIO and fixed parent lookup from DT.
- Risks/study notes: lock waits are unbounded busy loops; `BUG_ON(!hb_clk->reg)` makes mapping failure fatal; mapped register space is never unmapped because these are long-lived early clocks.

## `sources/bpf-next/drivers/clk/clk-hsdk-pll.c`
- Purpose: Synopsys HSDK PLL driver with table-driven discrete rates for core, general-purpose, and HDMI PLLs.
- Key symbols: `hsdk_pll_cfg` tables encode supported rates and divider fields; `hsdk_pll_recalc_rate()` derives rate from register fields; `hsdk_pll_core_update_rate()` adds the interface-clock divider side effect for high core frequencies.
- Integration: one early `CLK_OF_DECLARE` path for the core PLL and a normal platform driver for GP/HDMI PLLs; uses MMIO resources and OF match data.
- Risks/study notes: only rates present in the static tables are legal; lock handling is a fixed `udelay(100)` plus status check, not a true poll loop.

## `sources/bpf-next/drivers/clk/clk-k210.c`
- Purpose: full clock tree for Canaan Kendryte K210, covering PLLs, ACLK, mux/divider/gate child clocks, and early PLL1 bring-up.
- Key symbols: `k210_clk_cfgs[]` is the per-clock hardware map; `k210_pll_enable_hw()` contains the PLL0 reparenting sequence to keep CPU/SRAM alive; `k210_register_*()` helpers build the tree; `k210_clk_early_init()` powers PLL1 before normal init.
- Integration: early `CLK_OF_DECLARE` provider backed by `k210_sysclk`, with parent links expressed via `clk_parent_data` and many clocks marked `CLK_IS_CRITICAL`.
- Risks/study notes: `k210_aclk_set_selector()` clears bits with `reg &= K210_ACLK_SEL` instead of `~K210_ACLK_SEL`, which would clobber unrelated selector bits and looks like a bug; failure paths mostly leak partially registered clocks, acceptable for early boot but worth noting.

## `sources/bpf-next/drivers/clk/clk-lan966x.c`
- Purpose: Microchip LAN966x/LAN969x clock driver for configurable generic clocks plus a small bank of simple gated clocks.
- Key symbols: `lan966x_gck_ops` supports enable, mux, divider, and recalc; `lan966x_match_data` selects names/counts per SoC; `lan966x_gate_clk_register()` layers generic `clk-gate` helpers on a second MMIO region.
- Integration: platform driver with OF match data, `clk_hw_onecell_data`, and optional second resource for gate-only clocks.
- Risks/study notes: `base` and `init` are file-global mutable state, so the implementation assumes a single active controller instance; `determine_rate()` uses `<= DIV_MAX` while the register stores `div - 1`, so the divisor edge looks easy to get wrong.

## `sources/bpf-next/drivers/clk/clk-lmk04832.c`
- Purpose: SPI/regmap driver for TI LMK04832, exposing internal VCO, SYSREF clock, paired device clocks, and per-output clocks.
- Key symbols: very large register map; `lmk04832_vco_*()` handles PLL2/VCO configuration; `lmk04832_sclk_sync_sequence()` implements the datasheet SYSREF/SYNC sequence; `lmk04832_register_clkout()` builds one DCLK per channel pair and one muxed output per channel.
- Integration: depends on an enabled `oscin` parent clock, SPI regmap, DT child nodes for per-output config (`reg`, `ti,clkout-fmt`, `ti,clkout-sysref`), and exports a onecell provider.
- Risks/study notes: many rate operations require exact divider/VCO matches and return `-EINVAL` otherwise; the driver indexes `lmk->clkout[reg]` from child `reg` without a visible bounds check; SYNC is stateful and re-run on SCLK/DCLK rate changes.

## `sources/bpf-next/drivers/clk/clk-lochnagar.c`
- Purpose: board-level clock routing for Cirrus Lochnagar 1/2, mainly enable bits plus parent selection among many board clocks.
- Key symbols: `lochnagar1_clk_parents[]` / `lochnagar2_clk_parents[]`, descriptor tables `lochnagar*_clks[]`, and `lochnagar_clk_ops` implementing prepare/unprepare plus muxing.
- Integration: platform driver obtains regmap from the parent MFD, registers only the clocks present in the chosen board config, and exports clocks by DT index.
- Risks/study notes: no rate calculation or gating status ops exist, so this is strictly a control-plane mux/enable layer; invalid parent reads return `clk_hw_get_num_parents(hw)` as a sentinel-style error.

## `sources/bpf-next/drivers/clk/clk-loongson1.c`
- Purpose: early DT clock setup for Loongson-1 LS1B/LS1C using statically declared PLL/divider/fixed-factor clocks.
- Key symbols: macro-generated `ls1b_*` / `ls1c_*` clock objects; `ls1x_pll_recalc_rate()` interprets fixed/int/frac PLL fields; `ls1x_divider_set_rate()` toggles a bypass bit around divider writes.
- Integration: `CLK_OF_DECLARE` init maps the register block once, patches each `ls1x_clk.reg`, registers the hardware clocks, then adds a onecell provider.
- Risks/study notes: `ls1x_pll_rate_part()` uses `GENMASK(shift + width, shift)`, which looks one bit wider than the common `width - 1` pattern and deserves verification; divider programming has no hardware-ready polling.

## `sources/bpf-next/drivers/clk/clk-loongson2.c`
- Purpose: table-driven platform clock driver for multiple Loongson-2 families, mixing custom PLL/scale clocks with generic divider/gate/fixed helpers.
- Key symbols: `loongson2_clk_board_info` arrays define each SoC tree; custom recalc ops are `loongson2_pll_recalc_rate()` and `loongson2_freqscale_recalc_rate()`; `loongson2_clk_probe()` materializes the table into `clk_hw_onecell_data`.
- Integration: platform-driver only, using `readq()` MMIO, devm clock registration, OF match data, and parent refclk from DT.
- Risks/study notes: probe iterates `data[i]` up to `clks_num`, so it assumes the board-info table is dense and ordered by `id`; that matches the visible tables but is a structural assumption.

## `sources/bpf-next/drivers/clk/clk-max77686.c`
- Purpose: PMIC 32 kHz output clock driver shared across MAX77686, MAX77802, and MAX77620.
- Key symbols: chip-specific `max77686_hw_clk_info` tables, shared `max77686_clk_ops`, `of_clk_max77686_get()` index lookup, and optional `clock-output-names` override from the parent OF node.
- Integration: platform child of the PMIC/MFD, using parent regmap plus both OF provider registration and `clkdev` aliases.
- Risks/study notes: `max77686_clk_unprepare()` uses `~mask` as the new value in `regmap_update_bits()`, which works because the mask truncates it but obscures intent; `is_prepared()` converts any regmap read failure to plain `-EINVAL`.

## `sources/bpf-next/drivers/clk/clk-max9485.c`
- Purpose: I2C driver for the MAX9485 programmable audio clock generator, exposing one rate-programmable clock and three simple outputs.
- Key symbols: `max9485_rates[]` is the discrete frequency table; `max9485_update_bits()` writes the device’s single cached register byte; `max9485_clks[]` describes the four exported clocks and parent relationships.
- Integration: depends on parent `xclk`, regulator `vdd`, optional reset GPIO, OF `clock-output-names`, and sleep PM restore of the cached register.
- Risks/study notes: `max9485_of_clk_get()` has no visible bounds check on `clkspec->args[0]`; hardware state is modeled as a cached byte, so any out-of-band register change would desynchronize the driver.

## `sources/bpf-next/drivers/clk/clk-milbeaut.c`
- Purpose: Socionext Milbeaut M10V CCU driver split between early fixed clock registration and later platform-driver completion of programmable dividers/muxes.
- Key symbols: fixed-factor PLL tables (`m10v_pll_fixed_data`), programmable divider/mux factor tables, custom `m10v_clk_divider_ops` with write-enable semantics and optional stabilization polling, early `m10v_cc_init()` provider bootstrap.
- Integration: global `m10v_clk_data` is seeded early with `-EPROBE_DEFER`; platform probe later fills the rest from MMIO and DT parent name.
- Risks/study notes: the driver is singleton-oriented because `m10v_clk_data` is global; `m10v_clk_divider_set_rate()` logs stabilization timeouts but still returns success.

## `sources/bpf-next/drivers/clk/clk-moxart.c`
- Purpose: very small early DT clock driver for MOXA ART PLL and APB clocks, both modeled as fixed factors derived from strap/config registers.
- Key symbols: `moxart_of_pll_clk_init()` reads multiplier bits from `base + 0x30`; `moxart_of_apb_clk_init()` maps APB divider bits from `base + 0xc` through a small lookup table.
- Integration: `CLK_OF_DECLARE` only; registers each clock as a fixed-factor provider and also as a `clkdev` alias.
- Risks/study notes: `of_clk_get()` is used only as a sanity check and the handle is not otherwise used; this file is entirely read-only, with no runtime rate or gate control.

## `sources/bpf-next/drivers/clk/clk-multiplier.c`
- Purpose: generic Common Clock Framework multiplier primitive for MMIO-backed multiplication factors.
- Key symbols: `clk_mult_readl/writel()` handle endianness; `__bestmult()` searches for the best multiplier and optionally re-requests a parent rate; exported `clk_multiplier_ops` supports recalc/determine/set.
- Integration: intended for reuse by SoC drivers via `struct clk_multiplier` from `clk-provider.h`.
- Risks/study notes: the rate search loop starts at multiplier 1, so `CLK_MULTIPLIER_ZERO_BYPASS` is only reflected in recalc/set semantics, not in rate determination; `set_rate()` does not independently clamp the factor to the field width.

## `sources/bpf-next/drivers/clk/clk-mux.c`
- Purpose: generic adjustable mux clock implementation for MMIO selector fields, including table-based mappings and hiword-mask writes.
- Key symbols: `clk_mux_val_to_index()` / `clk_mux_index_to_val()` convert between register values and parent indices; `clk_mux_set_parent()` handles normal vs hiword update format; `__clk_hw_register_mux()` is the common allocator/registrar.
- Integration: exports standard ops (`clk_mux_ops`, read-only variant) and registration helpers used by many SoC-specific clock drivers.
- Risks/study notes: invalid register contents can make `clk_mux_get_parent()` return a negative error cast to `u8`; hiword validation only checks the selector field fits in the low 16-bit write window.

## `sources/bpf-next/drivers/clk/clk-nomadik.c`
- Purpose: Nomadik SRC clock controller support, covering global SRC setup, PLL clocks, gated source clocks, HCLK divider, reboot workaround, and debugfs visibility.
- Key symbols: `nomadik_src_init()` maps SRC, configures timer clock source bits, applies optional oscillator-disable DT properties, and registers a reboot notifier; `pll_clk_*` and `src_clk_*` implement the actual clock ops.
- Integration: early `CLK_OF_DECLARE` consumers rely on the global `src_base`; debugfs reports boot/current/requested gate status from SRC registers.
- Risks/study notes: gate enable/disable paths spin until hardware status changes with no timeout; reboot path forcibly enables the main crystal because reboot depends on it.

## `sources/bpf-next/drivers/clk/clk-npcm7xx.c`
- Purpose: Nuvoton NPCM7xx clock tree initialization, mostly reflecting bootloader-programmed PLL/mux/divider state into CCF.
- Key symbols: custom PLL `recalc_rate` over `PLLCON*`; static mux/divider tables encode register layout and exported clock IDs; `npcm7xx_clk_init()` ioremaps the block, registers PLLs/fixed divs/muxes/dividers, and adds a onecell provider.
- Integration: early `CLK_OF_DECLARE` only, using common mux/divider helpers plus custom PLL wrappers.
- Risks/study notes: the file comment says clocks are bootloader-initialized and “allow only reading”, but muxes/dividers are registered with normal mutable helper ops, so the framework can still change them unless callers avoid doing so.
