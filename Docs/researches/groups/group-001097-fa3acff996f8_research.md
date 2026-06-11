## `sources/bpf-next/drivers/clk/clk-npcm8xx.c`
- Purpose: read-only common-clock driver for Nuvoton NPCM8xx; it assumes boot firmware already programmed the clock tree and only recalculates/export current rates.
- Key symbols/config: register/bitfield definitions for `CLKSEL`, `CLKDIV*`, `PLLCON*`; topology is table-driven through `npcm8xx_pll_clks`, `npcm8xx_muxes`, `npcm8xx_pre_divs`, and `npcm8xx_divs`; `npcm8xx_clk_pll_recalc_rate()` derives PLL output from `INDV/FBDV/OTDV1/OTDV2`.
- Dependencies/integration/risks: auxiliary-bus probe consumes `struct npcm_clock_adev` base MMIO and publishes a `clk_hw_onecell_data` keyed by `NPCM8XX_NUM_CLOCKS`; static globals like `clk_base` and temporary `hw_*` dividers imply single-instance assumptions; the regular divider-registration loop never stores `div_data->hw`, unlike pre-dividers, so later internal reuse of those `hw`s would be fragile.

## `sources/bpf-next/drivers/clk/clk-nspire.c`
- Purpose: early-boot OF clock setup for TI-Nspire platforms, deriving a base clock and AHB divider from one MMIO register.
- Key symbols/config: `struct nspire_clk_info`, `EXTRACT()`, and the two decode helpers `nspire_clkinfo_cx()` / `nspire_clkinfo_classic()` implement different bitfield formulas; `CLK_OF_DECLARE()` binds both base-clock and AHB-divider providers.
- Dependencies/integration/risks: uses `of_iomap()`, `of_clk_get_parent_name()`, and fixed-rate/fixed-factor clock registration only; no runtime driver/remove path exists; the `CX_UNKNOWN` multiplier is opaque and worth checking against hardware docs when validating derived rates.

## `sources/bpf-next/drivers/clk/clk-palmas.c`
- Purpose: PMIC clock driver for Palmas 32 kHz outputs, with optional external sleep-pin control.
- Key symbols/config: `struct palmas_clk32k_desc` describes per-output register/mask/delay data; `palmas_clks_ops` implements prepare/unprepare/state for fixed 32768 Hz clocks; DT match data selects either `clk32kg` or `clk32kgaudio`.
- Dependencies/integration/risks: depends on Palmas MFD helpers like `palmas_update_bits()`, `palmas_read()`, and `palmas_ext_control_req_config()`; probe parses `ti,external-sleep-control`, preconfigures sleep behavior, registers the clock, then adds an OF provider; externally controlled clocks are treated as always prepared and are never locally disabled.

## `sources/bpf-next/drivers/clk/clk-plldig.c`
- Purpose: LS1028A display PLLDIG driver for pixel/display outputs, exposing a programmable divider on top of a fixed VCO.
- Key symbols/config: `PLLDIG_*` register/mask definitions, `plldig_init()` for initial MFD/fractional setup, `plldig_determine_rate()` / `plldig_set_rate()` for `RFDPHI1`, and DT property `fsl,vco-hz` for user-specified VCO frequency.
- Dependencies/integration/risks: platform/MMIO driver with one parent input and OF clock provider; lock polling uses `readl_poll_timeout_atomic()`; `plldig_recalc_rate()` checks `PLLDIG_SSCGBYP_ENABLE` in `PLLDV` even though the bit is defined from `PLLFM`, which is a visible point to audit.

## `sources/bpf-next/drivers/clk/clk-pwm.c`
- Purpose: wraps a PWM output as a clock source, essentially turning a fixed-period PWM into a fixed-rate 50% duty clock.
- Key symbols/config: `struct clk_pwm`, dual ops tables for atomic vs sleepable PWM backends, `clock-frequency` DT override, and `pwm_set_relative_duty_cycle(..., 1, 2)` for a 50% waveform.
- Dependencies/integration/risks: consumes a PWM via `devm_pwm_get()`, validates the PWM period against the requested frequency, registers a no-parent clock, and exports it with `"pwm-clock"` compatibility; rate changes are not supported after probe, and disable paths ignore PWM API errors.

## `sources/bpf-next/drivers/clk/clk-qoriq.c`
- Purpose: large SoC-family clockgen initializer for Freescale/NXP QorIQ parts, building PLL/divider/mux clocks plus legacy and modern OF provider interfaces.
- Key symbols/config: `clockgen_chipinfo` tables encode per-compatible topology, register layout, and peripheral hookups; `create_sysclk()`, `create_coreclk()`, `create_plls()`, and `create_muxes()` build the hierarchy; `clockgen_clk_get()` serves phandle requests using `QORIQ_CLK_*` selectors.
- Dependencies/integration/risks: mixes MMIO clockgen registers, optional GUTS/RCW reads, `dt-bindings/clock/fsl,qoriq-clockgen.h`, legacy `CLK_OF_DECLARE()` nodes, and a follow-on `qoriq-cpufreq` platform device; the whole driver is a singleton (`static struct clockgen`) with legacy-init ordering hacks, and cmux filtering depends on a heuristic that treats the current default parent rate as the maximum allowed core rate.

## `sources/bpf-next/drivers/clk/clk-renesas-pcie.c`
- Purpose: I2C/regmap driver for Renesas 9-series PCIe clock generators, exporting each DIF output as a clock and programming board-specific signal settings.
- Key symbols/config: custom 1-byte read/write regmap transport, `struct rs9_chip_info` for 2/4/8-output variants, DT parsing of `renesas,out-amplitude-microvolt`, `renesas,out-spread-spectrum`, and per-child `renesas,slew-rate`, plus VID/DID verification in probe.
- Dependencies/integration/risks: registers each DIF output as a fixed-factor clock, adds a phandle-based provider, and uses regcache sync across suspend/resume; output frequency is not synthesized here, only control bits are updated; naming of child nodes must match the hardcoded `"DIF%d"` lookup.

## `sources/bpf-next/drivers/clk/clk-rk808.c`
- Purpose: provides RK808-family PMIC 32.768 kHz clock outputs, with an always-available `clkout1` and variant-specific control of `clkout2`.
- Key symbols/config: `struct rk808_clkout`, separate ops for RK808-style and RK817/RK809-style control registers, `rkpmic_get_ops()` variant switch, and `of_clk_rk808_get()` index-based provider.
- Dependencies/integration/risks: probe inherits the parent MFD OF node, pulls the PMIC regmap from the parent, registers two clocks, and exposes them through `devm_of_clk_add_hw_provider()`; `rk817_clkout2_is_prepared()` converts regmap read failures into `0`, which hides errors; all rates are hardcoded to 32768 Hz.

## `sources/bpf-next/drivers/clk/clk-rp1.c`
- Purpose: full clock manager for Raspberry Pi RP1, modeling PLL cores, primary/secondary channels, phase outputs, general clocks, and externally managed variable-rate sources.
- Key symbols/config: descriptor-driven registration via `struct rp1_clk_desc` and `REGISTER_PLL/REGISTER_CLK`, huge register map definitions, onecell indices from `dt-bindings/clock/raspberrypi,rp1-clocks.h`, special cached-rate coupling for `pll_audio_core`/`pll_audio`/`clk_i2s`, and placeholder `varsrc` clocks for MIPI byte clocks.
- Dependencies/integration/risks: uses MMIO through a regmap with driver-managed spinlocking, publishes a `clk_hw_onecell_data`, and relies heavily on parent tables encoded in static descriptors; file-scope globals and static descriptors suggest single-instance assumptions; several power-state helpers look semantically surprising (`*_is_on` checks PD/RST bits, `*_off` writes zero), so hardware meaning of those bits is a key audit point.

## `sources/bpf-next/drivers/clk/clk-rpmi.c`
- Purpose: mailbox-based clock driver for the RISC-V RPMI clock service, discovering clocks dynamically and controlling them through message exchanges.
- Key symbols/config: `struct rpmi_clk_context`, `struct rpmi_clk`, discrete vs linear rates in `union rpmi_clk_rates`, message structs for attribute/rate/config RPCs, and `rpmi_clk_enumerate()` which builds each `clk_hw`.
- Dependencies/integration/risks: depends on RPMI mailbox helpers, validates protocol/service versions, queries maximum message size, enumerates all clocks, and exports them through a onecell provider; `recalc_rate()` returns transport/protocol errors through an `unsigned long` API, which can produce bogus large rates; the multi-message supported-rate fetch path is subtle and worth checking carefully.

## `sources/bpf-next/drivers/clk/clk-s2mps11.c`
- Purpose: shared Samsung PMIC clock-output driver for S2MPG10/S2MPS11/S2MPS13/S2MPS14/S5M8767 families.
- Key symbols/config: `struct s2mps11_clk`, shared `s2mps11_clks_init` entries for `AP/CP/BT`, DT parsing from a `clocks` child node with `clock-output-names`, and variant-specific register selection in probe.
- Dependencies/integration/risks: uses the parent `sec_pmic_dev` regmap, registers each clock plus a `clkdev` lookup, and adds an OF onecell provider; S2MPS14 skips the CP clock, so consumers must tolerate a sparse set; remove path manually drops the saved OF-node reference and each lookup entry.

## `sources/bpf-next/drivers/clk/clk-scmi.c`
- Purpose: SCMI protocol clock driver that maps firmware-described clocks into common-clock providers with optional state, rate, parent, and OEM duty-cycle support.
- Key symbols/config: `struct scmi_clk`, feature bitmap `SCMI_CLK_*`, dynamic per-feature `clk_ops` synthesis in `scmi_clk_ops_alloc()` / `scmi_clk_ops_select()`, parent mapping through `clk_parent_data`, and rate-range setup from `scmi_clock_info`.
- Dependencies/integration/risks: consumes the SCMI clock protocol, checks whether the transport supports atomic operations, allocates per-probe ops combinations, and exports a onecell provider; parent `hw` pointers are populated from other SCMI clock IDs in the same array, so registration order and firmware parent numbering matter; duty-cycle support is detected by probing an OEM config key during registration.

## `sources/bpf-next/drivers/clk/clk-scpi.c`
- Purpose: SCPI clock driver for both variable-rate clocks and DVFS clocks, with optional registration of a virtual `scpi-cpufreq` device.
- Key symbols/config: `struct scpi_clk`, two ops tables (`scpi_clk_ops` and `scpi_dvfs_ops`), per-child node matching on `"arm,scpi-dvfs-clocks"` vs `"arm,scpi-variable-clocks"`, and ID lookup through `clock-indices`.
- Dependencies/integration/risks: depends on `get_scpi_ops()`, registers clocks from each child node under `"arm,scpi-clocks"`, and publishes a custom phandle resolver that matches SCPI IDs rather than child order; `scpi_clocks_remove()` calls `of_clk_del_provider(np)` inside a child loop, which looks like cleanup against the parent node instead of each child provider.

## `sources/bpf-next/drivers/clk/clk-si514.c`
- Purpose: adjustable Silicon Labs Si514 oscillator driver that computes and programs multiplier/divider fields to realize a requested output frequency.
- Key symbols/config: `struct clk_si514_muldiv`, fixed constants `FXO`, `FVCO_MIN/MAX`, `HS_DIV_MAX`, register helpers `si514_get_muldiv()` / `si514_set_muldiv()`, and output enable through `SI514_CONTROL_OE`.
- Dependencies/integration/risks: uses I2C regmap with bulk access, exposes a single no-parent clock provider, and recalibrates after rate changes with a 10 ms wait; `determine_rate()` writes an error code into `req->rate` instead of returning failure, which is a visible API misuse; rate changes intentionally disable output and leave it disabled if programming fails.

## `sources/bpf-next/drivers/clk/clk-si521xx.c`
- Purpose: I2C/regmap driver for Skyworks Si521xx PCIe clock generators, exporting each populated differential output and controlling its output-enable bit.
- Key symbols/config: OE/register layout encoding via `SI521XX_OE_MAP(...)`, `si521xx_diff_idx_to_reg_bit()` to map logical output indices to control bits, fixed `4x` parent-rate relationship in the clock ops, and DT property `skyworks,out-amplitude-microvolt`.
- Dependencies/integration/risks: uses a custom 1-byte regmap protocol, registers each DIFF output with `CLK_SET_RATE_PARENT`, adds a phandle provider by index, and syncs cached register state on suspend/resume; OF match data for `"skyworks,si52147"` uses a different OE map than the I2C ID table, which is the most obvious thing to verify before trusting channel population.
