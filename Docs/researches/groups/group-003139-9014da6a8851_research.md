## `sources/bpf-next/drivers/resctrl/test_mpam_resctrl.c`
Purpose: KUnit coverage for MPAM `mbw_max`/percentage conversion logic that is included into `mpam_resctrl.c`, not built as a standalone unit.

Important symbols/configuration: `percent_value_cases[]` encodes spec-derived fixed-point reference vectors; `__prepare_percent_value_test()` synthesizes `mpam_props` with `mpam_feat_mbw_max`; tests cover `mba_class_use_mbw_max()`, `get_mba_granularity()`, `percent_to_mbw_max()`, `mbw_max_to_percent()`, and round-trip stability across `bwa_wd` widths 1..16.

Dependencies/integration: Depends on driver internals such as `struct mpam_props`, feature setters, and MBA helpers; parameterized with `KUNIT_ARRAY_PARAM` and a custom width generator for exhaustive width testing.

Risks/study notes: Assumes the driver uses round-to-nearest semantics and warns when low-width behavior deviates. Good reference for intended numerical boundaries: width validation, saturation at 1% granularity, exactness at 0/100%, and stability expectations when converting between coarse and fine representations.

## `sources/bpf-next/drivers/reset/Kconfig`
Purpose: Top-level build-time menu for the reset-controller subsystem and all concrete reset controller drivers under `drivers/reset`.

Important symbols/configuration: `ARCH_HAS_RESET_CONTROLLER` gates default enablement of `RESET_CONTROLLER`; individual `CONFIG_RESET_*` entries encode architecture dependencies, `COMPILE_TEST` coverage, default selection policy, and secondary `select` relationships such as `AUXILIARY_BUS`, `REGMAP_MMIO`, `MFD_SYSCON`, or `RESET_SIMPLE`.

Dependencies/integration: This file is the feature matrix for the directory `Makefile`; the `source` statements delegate submenus to vendor subdirectories (`amlogic`, `hisilicon`, etc.).

Risks/study notes: Some entries are early-boot critical and default to `y` on target arches, while others are auxiliary/module oriented. A few help texts reveal design expectations, such as `RESET_SIMPLE` serving contiguous bit-toggling controllers and several drivers being auxiliary-bus children rather than plain platform devices.

## `sources/bpf-next/drivers/reset/Makefile`
Purpose: Build manifest for the reset subsystem.

Important symbols/configuration: Always builds `core.o` and vendor subdirectories; each `obj-$(CONFIG_RESET_...)` maps a Kconfig symbol to one concrete driver object.

Dependencies/integration: Directly mirrors `drivers/reset/Kconfig`; subdirectory ordering matters only for compilation grouping, not runtime registration.

Risks/study notes: Useful as the quickest inventory of implemented reset providers. If a driver appears in Kconfig but not here, or vice versa, it is a build bug; the visible mapping is internally consistent for the listed files.

## `sources/bpf-next/drivers/reset/amlogic/Kconfig`
Purpose: Amlogic-specific reset-driver configuration.

Important symbols/configuration: `RESET_MESON_COMMON` is an internal tristate helper exporting shared logic via `REGMAP`; `RESET_MESON` is the main MMIO controller; `RESET_MESON_AUX` is an auxiliary-bus variant; `RESET_MESON_AUDIO_ARB` handles a separate audio memory-arbiter reset block.

Dependencies/integration: `RESET_MESON` selects `REGMAP_MMIO` and the common core; `RESET_MESON_AUX` selects `AUXILIARY_BUS` plus the common core. The split matches the source layout.

Risks/study notes: The common helper being its own symbol means symbol/export namespace handling matters; auxiliary users can be built independently from the platform driver.

## `sources/bpf-next/drivers/reset/amlogic/Makefile`
Purpose: Build manifest for Amlogic reset drivers.

Important symbols/configuration: Maps `CONFIG_RESET_MESON`, `CONFIG_RESET_MESON_AUX`, `CONFIG_RESET_MESON_COMMON`, and `CONFIG_RESET_MESON_AUDIO_ARB` to their corresponding objects.

Dependencies/integration: Reflects the layered design: common core plus two front-ends and one special-purpose audio arbiter driver.

Risks/study notes: `reset-meson-common.o` must be present whenever either main or auxiliary users need exported symbols; the Kconfig `select` relationships are what enforce that.

## `sources/bpf-next/drivers/reset/amlogic/reset-meson-audio-arb.c`
Purpose: Reset controller for the Amlogic A113/AXG/SM1 audio memory arbiter block.

Important symbols/configuration: `struct meson_audio_arb_data` owns the register window, gate clock, reset bit table, and `reset_controller_dev`; `axg_audio_arb_reset_bits[]` and `sm1_audio_arb_reset_bits[]` map DT reset IDs to hardware bit positions; `ARB_GENERAL_BIT` is enabled at probe to turn on the arbiter globally.

Dependencies/integration: Platform driver matched by OF compatible; depends on a block clock being enabled and uses raw MMIO plus a spinlock for register updates; registers through `devm_reset_controller_register()`.

Risks/study notes: The driver assumes `id` indexes valid entries in the reset-bit table and does not add explicit bounds checks beyond `nr_resets`. Removal writes `0` to disable all access, so consumers must tolerate a hard shutdown on unbind.

## `sources/bpf-next/drivers/reset/amlogic/reset-meson-aux.c`
Purpose: Auxiliary-bus front-end that exposes reset controllers for Meson clock subdevices using a shared parent regmap.

Important symbols/configuration: Static `meson_reset_param` instances describe reset count, level register offset, and whether toggle-style reset semantics are needed. `meson_reset_aux_ids[]` binds auxiliary device names like `a1-audio-clkc.rst-a1` to those parameter blocks.

Dependencies/integration: Pulls a regmap from `adev->dev.parent` via `dev_get_regmap()` and delegates all controller creation to `meson_reset_controller_register()` from the common core.

Risks/study notes: Probe fails with `-EINVAL` if the parent does not publish a regmap. All hardware semantics are table-driven; adding a new auxiliary-reset domain is mostly data plumbing.

## `sources/bpf-next/drivers/reset/amlogic/reset-meson-common.c`
Purpose: Shared Meson reset-controller implementation and exported ops for both platform and auxiliary drivers.

Important symbols/configuration: `struct meson_reset` holds `meson_reset_param`, `regmap`, and `reset_controller_dev`; `meson_reset_offset_and_bit()` derives register offset/bit from a linear reset ID using `regmap` stride; exported ops are `meson_reset_ops` and `meson_reset_toggle_ops`; `meson_reset_controller_register()` allocates and registers a controller.

Dependencies/integration: Uses `regmap_write`, `regmap_update_bits`, and `regmap_read`; exported in namespace `MESON_RESET` for reuse by other Meson modules.

Risks/study notes: Status ignores `regmap_read()` errors and just interprets `val`, so callers may see stale/undefined status on read failure. The design assumes resets are arranged as contiguous bitfields across equally strided registers.

## `sources/bpf-next/drivers/reset/amlogic/reset-meson.c`
Purpose: Primary MMIO-backed reset controller for several Meson SoC families.

Important symbols/configuration: Per-SoC `meson_reset_param` tables define reset count and register layout (`meson8b_param`, `meson_a1_param`, `meson_s4_param`, `t7_param`); `meson_reset_dt_ids[]` ties compatibles to those layouts; `regmap_config` is fixed 32-bit/4-byte stride MMIO.

Dependencies/integration: Platform driver maps one MMIO resource, wraps it in regmap, and reuses `meson_reset_controller_register()` from the common layer.

Risks/study notes: All family variation is declarative, which keeps probe simple but means any layout mismatch in DT compatible data propagates directly into wrong register accesses.

## `sources/bpf-next/drivers/reset/amlogic/reset-meson.h`
Purpose: Shared interface between Meson reset modules.

Important symbols/configuration: `struct meson_reset_param` is the central hardware-description contract: reset ops, count, reset register offset, level register offset, and active-low level semantics. Declares `meson_reset_controller_register()` and exported ops symbols.

Dependencies/integration: Included by `reset-meson.c`, `reset-meson-aux.c`, and `reset-meson-common.c`.

Risks/study notes: Minimal ABI surface; the struct layout effectively defines the extension point for new Meson reset domains.

## `sources/bpf-next/drivers/reset/core.c`
Purpose: Core reset-controller framework: provider registration, consumer acquisition, shared/exclusive semantics, array handling, devres wrappers, firmware-node lookup, and reset-gpio fallback synthesis.

Important symbols/configuration: `struct reset_control` tracks provider link, reference count, ownership mode, deassert/trigger counts, and acquisition lock; `reset_controller_register()/unregister()` manage provider lists; `__fwnode_reset_control_get()` resolves `resets` or `reset-gpios`; bulk/array helpers preserve ordering and rollback semantics; optional `RESET_GPIO` fallback dynamically creates auxiliary reset-gpio devices.

Dependencies/integration: Deeply tied to firmware nodes, OF/ACPI, devres, SRCU, IDA, auxiliary bus, GPIO lookup APIs, and every driver implementing `struct reset_controller_dev`. Default translation is `fwnode_reset_simple_xlate()` when providers do not supply a custom xlate.

Risks/study notes: This file encodes the real subsystem semantics: shared resets are reference-counted on deassert/reset, exclusive resets require acquisition, and provider removal nulls `rcdev` under SRCU rather than forcibly freeing live consumer handles. The reset-gpio path is notable because it synthesizes providers lazily from consumer-side properties, so debugging missing resets may require checking both provider lists and GPIO fallback creation.

## `sources/bpf-next/drivers/reset/hisilicon/Kconfig`
Purpose: Kconfig entries for HiSilicon reset drivers.

Important symbols/configuration: `COMMON_RESET_HI3660` and `COMMON_RESET_HI6220` are independent tristates, both defaulting on `ARCH_HISI`.

Dependencies/integration: Maps directly to the two source files in `hisilicon/Makefile`.

Risks/study notes: Naming uses `COMMON_RESET_*` rather than `RESET_*`, so searches for `CONFIG_RESET_` alone will miss them.

## `sources/bpf-next/drivers/reset/hisilicon/Makefile`
Purpose: Build manifest for HiSilicon reset controllers.

Important symbols/configuration: `CONFIG_COMMON_RESET_HI6220 -> hi6220_reset.o`, `CONFIG_COMMON_RESET_HI3660 -> reset-hi3660.o`.

Dependencies/integration: Simple one-to-one mapping with the local Kconfig symbols.

Risks/study notes: No shared helper object; each driver is self-contained.

## `sources/bpf-next/drivers/reset/hisilicon/hi6220_reset.c`
Purpose: Reset controller for Hi6220 sysctrl/mediactrl/aoctrl domains.

Important symbols/configuration: Three controller types (`PERIPHERAL`, `MEDIA`, `AO`) select different register layouts and op tables; peripheral IDs encode bank in the high byte and bit in the low byte; AO assert/deassert sequences additionally manage isolation and clock gating.

Dependencies/integration: Platform driver matched by three compatibles; regmap comes from `syscon_node_to_regmap(np)` and the provider uses plain `reset_controller_register()` rather than devm.

Risks/study notes: `PERIPH_MAX_INDEX` is `0x509`, so `nr_resets` is not “count of actual lines” so much as “maximum encodable ID”; consumer IDs must match the bank/bit encoding. The AO deassert ordering explicitly preserves vendor behavior over a potentially safer sequence.

## `sources/bpf-next/drivers/reset/hisilicon/reset-hi3660.c`
Purpose: Reset controller for Hi3660 using syscon-backed request/status register pairs.

Important symbols/configuration: Reset IDs are composed from `(offset << 8) | bit` via `hi3660_reset_xlate()`; `hi3660_reset_program_hw()` writes assert to `offset`, deassert to `offset + 4`; `reset` is implemented as assert then deassert.

Dependencies/integration: Probe looks up a syscon phandle, with fallback from `hisilicon,rst-syscon` to deprecated `hisi,rst-syscon`; registered at `arch_initcall()` time.

Risks/study notes: There is no bounds validation on phandle arguments beyond DT cell count. Early initcall suggests the controller is needed before typical module/platform probing finishes.

## `sources/bpf-next/drivers/reset/reset-a10sr.c`
Purpose: Reset controller for the Altera Arria10 System Resource chip’s HPS-exposed reset lines.

Important symbols/configuration: `a10sr_reset_shift()` translates logical reset IDs from dt-bindings into sparse hardware bit positions; `a10sr_reset_update()` programs an external regmap with active-low semantics (`assert ? 0 : mask`); status reads the external register bit state.

Dependencies/integration: Child platform driver under an MFD parent exposing `struct altr_a10sr` and `regmap`; controller registered with devm.

Risks/study notes: Unsupported IDs return `-EINVAL` from the translation helper. Hardware mapping is sparse and non-linear, so dt-binding changes must stay synchronized with `a10sr_reset_shift()`.

## `sources/bpf-next/drivers/reset/reset-aspeed.c`
Purpose: AST2700 reset controller driver exposed as auxiliary devices, split across two reset domains.

Important symbols/configuration: `ast2700_reset0_signals[]` and `ast2700_reset1_signals[]` are large per-reset tables containing register offset, bit mask, and whether the block has dedicated set/clear registers; `aspeed_reset_assert/deassert/status()` use either direct set/clear writes or locked read-modify-write.

Dependencies/integration: Auxiliary driver keyed by names like `clk_ast2700.reset0`; base MMIO address is passed in `platform_data`; OF node is inherited from the parent.

Risks/study notes: The `driver_data` pointer is cast away from `const`, but treated read-only. Dedicated-clear versus RMW paths are mixed in the same table, so correctness depends entirely on the per-signal metadata.

## `sources/bpf-next/drivers/reset/reset-ath79.c`
Purpose: AR71xx/ATH79 simple MMIO reset controller with reboot integration.

Important symbols/configuration: One 32-bit register represents 32 reset lines; `FULL_CHIP_RESET` is line 24 and is asserted from a registered restart handler.

Dependencies/integration: Platform driver maps one resource, registers a devm reset controller, then registers a restart handler.

Risks/study notes: No custom xlate means the framework default 1-cell indexing applies. The restart path reuses the same assert helper as normal consumers, making line 24 a platform-critical reserved reset in practice.

## `sources/bpf-next/drivers/reset/reset-axs10x.c`
Purpose: Synopsys AXS10x reset controller with pulse-only semantics.

Important symbols/configuration: Only `.reset` is implemented; `axs10x_reset_reset()` writes `BIT(id)` to the reset register, implying write-one-to-trigger behavior; supports 32 reset lines.

Dependencies/integration: Simple platform driver with one MMIO resource and devm registration.

Risks/study notes: No status/assert/deassert means consumers relying on level control will get framework `-ENOTSUPP`. The hardware contract is explicitly pulse-triggered.

## `sources/bpf-next/drivers/reset/reset-bcm6345.c`
Purpose: BCM6345 reset controller with active-low level bits and timed reset pulses.

Important symbols/configuration: `bcm6345_reset_update()` clears a bit to assert and sets a bit to deassert; `bcm6345_reset_reset()` asserts, sleeps 10–20 ms, deasserts, then sleeps again to let hardware become operational.

Dependencies/integration: Builtin platform driver with one 32-bit MMIO register and devm registration.

Risks/study notes: Uses `__raw_readl/__raw_writel`, so ordering is intentionally minimal. Long sleeps in reset are part of the API contract for this hardware.

## `sources/bpf-next/drivers/reset/reset-berlin.c`
Purpose: Marvell/Synaptics Berlin reset controller with encoded `(offset, bit)` reset IDs.

Important symbols/configuration: `berlin_reset_xlate()` builds IDs as `(offset << 8) | bit` with `bit < 32`; `.reset` writes the bit mask to the target register and waits `udelay(10)` for effect.

Dependencies/integration: Fetches a parent syscon regmap from the device-tree parent node; provider is registered via plain `reset_controller_register()`.

Risks/study notes: Only reset pulse is supported, not persistent assert/deassert or status. Consumer DT data must supply two cells with the register offset and bit number.

## `sources/bpf-next/drivers/reset/reset-brcmstb-rescal.c`
Purpose: Single-line reset controller for Broadcom SATA/PCIe RESCAL recalibration.

Important symbols/configuration: `.reset` sets `BRCM_RESCAL_START_BIT`, polls `BRCM_RESCAL_STATUS_BIT`, then clears start; custom `.of_xlate` always returns 0 so `#reset-cells = 0` works.

Dependencies/integration: Platform driver with one MMIO region; devm-registered reset provider exposing exactly one reset.

Risks/study notes: This is not a generic reset level control; it is a specialized recalibration trigger. Failure paths are surfaced with device error logs.

## `sources/bpf-next/drivers/reset/reset-brcmstb.c`
Purpose: Generic Broadcom STB SW_INIT-style reset controller spanning multiple banks.

Important symbols/configuration: Banked layout uses `SW_INIT_SET`, `SW_INIT_CLEAR`, `SW_INIT_STATUS` with `SW_INIT_BANK_SIZE`; `nr_resets` is computed from mapped resource size times 32 bits per bank.

Dependencies/integration: Platform driver, one MMIO resource, default 1-cell reset translation.

Risks/study notes: Runtime capacity depends on DT resource length, so an incorrectly sized resource truncates available reset IDs. Deassert includes a 100–200 µs sleep to cover hardware settling time.

## `sources/bpf-next/drivers/reset/reset-eic7700.c`
Purpose: ESWIN EIC7700 reset controller using a large static ID-to-register/bit map.

Important symbols/configuration: `eic7700_reset[]` is the core ABI table generated with `EIC7700_RESET(id, reg, bit)`; assert clears a bit, deassert sets a bit, and `.reset` adds a short 10–15 µs pulse delay. Probe also sets `CLEAR_BOOT_FLAG_BIT` then sleeps 50 ms so some CPU domains can be software-reset later.

Dependencies/integration: Platform driver maps MMIO, wraps it in a regmap with bounded register space, and exposes 1-cell OF reset IDs.

Risks/study notes: The reset count is `ARRAY_SIZE(eic7700_reset)`, so dt-bindings and table order must stay identical. The boot-flag side effect in probe is easy to miss but changes platform reset behavior globally.

## `sources/bpf-next/drivers/reset/reset-eyeq.c`
Purpose: Multi-domain, type-driven reset controller for several Mobileye EyeQ OLB reset blocks, instantiated as auxiliary devices.

Important symbols/configuration: Reset IDs pack `(domain, offset)` using `FIELD_PREP`; `eqr_domain_descriptor` tables define domain type, valid bitmask, and base offset; domain types (`EQR_EYEQ5_SARCR`, `ACRP`, `PCIE`, `EYEQ6H_SARCR`) control register protocol and busy-wait timings. `eqr_of_xlate_onecell/twocells()` validate against per-domain masks.

Dependencies/integration: Auxiliary driver with reused OF nodes; base address arrives via `platform_data`; provider registration chooses 1-cell or 2-cell OF translation based on domain count.

Risks/study notes: This is one of the more complex reset drivers here: it has per-domain mutexes, different active-state conventions, long ACRP timeouts, and explicit valid-hole masking. `nr_resets` is computed as popcount of valid masks, but consumer-visible IDs are packed domain/offset values, not dense 0..N indices.

## `sources/bpf-next/drivers/reset/reset-gpio.c`
Purpose: Generic one-line reset controller backed by a GPIO descriptor, typically synthesized by the core’s reset-gpio fallback path.

Important symbols/configuration: Probe acquires `"reset"` GPIO as `GPIOD_OUT_HIGH`; assert/deassert/status map directly to GPIO value 1/0/read; `fwnode_reset_n_cells = 2` mirrors GPIO specifiers even though only `args[0]` is returned by `reset_gpio_fwnode_xlate()`.

Dependencies/integration: Auxiliary driver named `reset.gpio`; expected to be created dynamically by `core.c` rather than directly from DT.

Risks/study notes: The controller exposes `nr_resets = 1` regardless of the GPIO specifier contents, so the second cell is metadata only. Initial output-high means reset starts asserted unless the GPIO consumer flags invert it.

## `sources/bpf-next/drivers/reset/reset-hsdk.c`
Purpose: Synopsys HSDK platform reset driver using separate control and trigger registers.

Important symbols/configuration: `rst_map[]` converts logical IDs to control bits; `hsdk_reset_config()` selects the target block, and `hsdk_reset_do()` starts a software reset then polls for auto-clear. `.deassert` is aliased to `.reset`, not a level release.

Dependencies/integration: Two MMIO resources are required: one control selector and one reset trigger block; registered via plain `reset_controller_register()`.

Risks/study notes: API semantics are unusual: deasserting a reset actually triggers a reset pulse. Consumers expecting persistent deassert support would misinterpret it, but that appears to match hardware capabilities.

## `sources/bpf-next/drivers/reset/reset-imx-scu.c`
Purpose: Firmware-mediated reset controller for i.MX8 SCU-managed MIPI resources.

Important symbols/configuration: `imx_scu_id_map[]` maps DT resource IDs to SCU control command IDs; only `.assert` is implemented, calling `imx_sc_misc_set_control()`. `imx_scu_xlate()` translates a resource ID to the internal table index.

Dependencies/integration: Requires an SCU IPC handle from `imx_scu_get_handle()` and firmware service headers; OF provider with 1 reset cell and devm registration.

Risks/study notes: The visible implementation supports only two CSI resources and only assertion, so this is a narrow, firmware-specific provider rather than a generic full reset API.

## `sources/bpf-next/drivers/reset/reset-imx7.c`
Purpose: SRC-backed reset controller for i.MX7, i.MX8MQ, and i.MX8MP families with per-variant signal tables and custom polarity/timing rules.

Important symbols/configuration: `struct imx7_src_signal` tables map every reset ID to `offset` and `bit`; per-variant `struct imx7_src_variant` carries the table and ops; `*_reset_set()` handles special cases like active-low enable bits and PCIe PHY release delays before register writes.

Dependencies/integration: Uses a syscon regmap attached to the current device node; one platform driver selects variant data from `of_match_table`.

Risks/study notes: Several resets are not simple “assert bit / clear bit” lines: some IDs invert logical meaning (`APPS_EN`, many MIPI DSI resets, `M4_ENABLE`, `PCIEPHY_PERST` on 8MP) and some require pre-deassert delay. The large variant tables are effectively the ABI surface.

## `sources/bpf-next/drivers/reset/reset-imx8mp-audiomix.c`
Purpose: Auxiliary reset controller for i.MX8MP AudioMix and i.MX8ULP LPAV-style blocks using small register/bit maps.

Important symbols/configuration: `imx8mp_reset_map[]` and `imx8ulp_reset_map[]` define offset, bit mask, and active-low property per line; `imx8mp_audiomix_update()` computes the written value from `assert` and `active_low`. Probe chooses which map to use from auxiliary `driver_data`.

Dependencies/integration: Auxiliary driver; it first tries to reuse the parent’s regmap, otherwise maps parent MMIO and builds a private regmap with an explicit cleanup action.

Risks/study notes: `val = (active_low ^ assert) ? mask : ~mask` relies on `regmap_update_bits()` masking off irrelevant bits; it looks odd but is correct under masked update semantics. The OF node is inherited from the parent auxiliary source.

## `sources/bpf-next/drivers/reset/reset-intel-gw.c`
Purpose: Intel gateway/RCU reset controller with optional legacy status-bit encoding and restart support.

Important symbols/configuration: Reset IDs pack request register offset, request bit, and optionally a distinct status bit using `FIELD_PREP`; `intel_set_clr_bits()` updates the request bit then polls the status register; `intel_reset_soc` distinguishes legacy 3-cell encoding from newer 2-cell encoding.

Dependencies/integration: Platform driver maps MMIO through regmap, reads `intel,global-reset` for reboot configuration, registers restart handler, and uses custom OF translation.

Risks/study notes: Provider `nr_resets` is never assigned in the visible probe path, so `intel_reset_xlate()` does not have a dense-range guard to consult anyway. The real consumer ABI is the encoded cells, not a flat count.

## `sources/bpf-next/drivers/reset/reset-k210.c`
Purpose: K210 peripheral reset controller backed by a syscon register.

Important symbols/configuration: Reset lines live in `K210_SYSCTL_PERI_RESET`; `K210_RST_MASK` defines which bit positions are legal, and `k210_rst_xlate()` rejects IDs outside that mask. `.reset` is assert, `udelay(10)`, deassert.

Dependencies/integration: Parent syscon regmap is fetched from the device-tree parent node; OF provider with 1-cell IDs and custom xlate.

Risks/study notes: `nr_resets = fls(K210_RST_MASK)` exposes the highest bit position rather than the number of valid resets; correctness therefore depends on the custom xlate masking out holes.

## `sources/bpf-next/drivers/reset/reset-k230.c`
Purpose: Rich reset controller for K230 with multiple hardware reset types, done bits, write-enable bits, auto-clear behavior, and type-specific delays.

Important symbols/configuration: `k230_resets[]` is the central map: register offset, reset type, done bit, and reset bit per ID. Helpers split behavior across `RST_TYPE_CPU0`, `CPU1`, `FLUSH`, `HW_DONE`, and `SW_DONE`; `k230_rst_update()`, `k230_rst_clear_done()`, and `k230_rst_wait_and_clear_done()` encode the low-level register protocol.

Dependencies/integration: Platform MMIO driver with one resource and spinlock-protected RMW; consumer IDs are plain 1-cell table indices from dt-bindings.

Risks/study notes: Semantics differ sharply by line type: some lines only support `.reset`, some support assert/deassert, one (`RST_SPI2AXI`) flips active polarity relative to the rest of `SW_DONE`, and multiple paths rely on fixed delays even after done-bit polling because done bits are not trusted to fully encode timing completion.

## `sources/bpf-next/drivers/reset/reset-lantiq.c`
Purpose: Lantiq/XWAY reset controller with separate “set” and “status” bit numbers encoded per reset.

Important symbols/configuration: Reset IDs are packed as `(status << 8) | set` by `lantiq_rcu_reset_xlate()` from 2-cell DT args; `lantiq_rcu_reset_update()` toggles the set bit then polls status with retries and `usleep_range`.

Dependencies/integration: Probe parses reset and status register offsets from the node’s address cells and fetches the parent syscon regmap.

Risks/study notes: Unlike simple controllers, the status bit can differ from the set bit, which is why two cells are required. Timeouts are implemented manually rather than with a poll helper, so long stalls produce repeated sleep loops.

## `sources/bpf-next/drivers/reset/reset-lpc18xx.c`
Purpose: Reset Generation Unit driver for LPC18xx/43xx with special handling for self-deasserting resets and M0-core persistent reset lines.

Important symbols/configuration: Control and active-status registers are split across two banks; `lpc18xx_rgu_setclear_reset()` preserves current active M0 reset state by reading status and mirroring bits when writing control; `.reset` deasserts explicitly only for the two M0 reset IDs. Probe computes a hardware-dependent `delay_us` from two clocks.

Dependencies/integration: Needs MMIO plus two named clocks (`reg`, `delay`); registers a restart sys-off handler that writes core reset and waits.

Risks/study notes: The clock-derived delay calculation is a hardware quirk worth retaining when studying timing. Most resets are self-deasserting, so assert/deassert semantics are meaningful mainly for the internal M0 lines.

## `sources/bpf-next/drivers/reset/reset-ma35d1.c`
Purpose: MA35D1 reset controller with a large static register/bit map and restart support.

Important symbols/configuration: `ma35d1_reset_map[]` is the authoritative ID-to-register mapping; `ma35d1_reset_update()` performs locked RMW on the target register; `MA35D1_RESET_CHIP` is used by the restart handler to trigger a whole-chip reset.

Dependencies/integration: Builtin platform driver with one MMIO window; OF node is mandatory; restart uses `devm_register_sys_off_handler()`.

Risks/study notes: Bounds are checked with `WARN_ON_ONCE(id >= ARRAY_SIZE(...))`. Since `nr_resets` comes from dt-bindings count, table/order drift would be dangerous.

## `sources/bpf-next/drivers/reset/reset-microchip-sparx5.c`
Purpose: Early switch-core reset driver for Microchip Sparx5/LAN966x, modeled as a reset provider whose actual `.reset` callback is a no-op because the reset is executed during probe.

Important symbols/configuration: `struct reset_props` describes which CPU-protect bit must be set and which reset register/bit to pulse; `sparx5_switch_reset()` protects the core, triggers reset, and polls for completion. LAN966x uses special local syscon mapping to support device removal.

Dependencies/integration: Platform driver needing a `cpu-syscon` phandle and one MMIO resource; registered at `postcore_initcall()` to run very early.

Risks/study notes: The functional reset side effect happens at probe, not when consumers call `.reset`, so the registered controller is largely a marker/provider after initialization. That is a non-obvious integration contract.

## `sources/bpf-next/drivers/reset/reset-mpfs.c`
Purpose: PolarFire SoC peripheral reset controller with both platform and auxiliary registration paths.

Important symbols/configuration: Resets are bits in `REG_SUBBLK_RESET_CR`; DT IDs reuse clock IDs, offset by `CLK_ENVM`, and `mpfs_reset_xlate()` rejects `CLK_RESERVED` to avoid fabric reset. `mpfs_reset_controller_register()` lets another driver spawn this controller as an auxiliary child.

Dependencies/integration: One implementation serves MFD/platform probing and auxiliary-device probing; auxiliary path receives a `regmap *` via `platform_data`. Exported symbol lives in namespace `MCHP_CLK_MPFS`.

Risks/study notes: The reuse of clock IDs as reset IDs is a key ABI detail. `nr_resets` is only 30, so the custom xlate is essential to remap from sparse clock numbering into dense controller indices.

## `sources/bpf-next/drivers/reset/reset-npcm.c`
Purpose: NPCM7xx/NPCM8xx reset controller with USB reset sequencing, optional restart support, and auxiliary clock-controller spawning for NPCM8xx.

Important symbols/configuration: `npcm_reset_xlate()` encodes `(offset << 8) | bit` but only allows offsets present in the SoC-specific `ipsrst` list; `npcm_usb_reset_*()` perform boot-time PHY/device/host sequencing keyed off GCR `MDLR` enable bits; restart uses `NPCM_SWRSTR` plus a configurable `nuvoton,sw-reset-number`.

Dependencies/integration: Platform MMIO driver plus syscon GCR lookup; SoC differences come from `of_match_table` data. For NPCM8xx it creates an auxiliary device named `clk-npcm8xx`.

Risks/study notes: `rc->info` is consumed in `npcm_usb_reset()` and later switch logic, but the visible probe never assigns it from match data before calling that function, which looks like a real integration bug in the shown subset. This file also mixes reset-controller duties with clock auxiliary-device bootstrapping.

## `sources/bpf-next/drivers/reset/reset-pistachio.c`
Purpose: Pistachio peripheral reset controller with sparse logical-to-hardware bit remapping.

Important symbols/configuration: `pistachio_reset_shift()` is the core translation logic, mapping contiguous DT IDs onto discontinuous hardware bit positions; assert/deassert are simple masked `regmap_update_bits()` calls on `PISTACHIO_SOFT_RESET`.

Dependencies/integration: Uses the parent syscon regmap and exposes `PISTACHIO_RESET_MAX + 1` resets.

Risks/study notes: Unsupported IDs return `-EINVAL` from the shift helper. The sparse mapping means the dt-binding numbering is not identical to hardware bit numbering.

## `sources/bpf-next/drivers/reset/reset-qcom-aoss.c`
Purpose: Qualcomm AOSS reset controller for subsystem restart lines on SDM845-class hardware.

Important symbols/configuration: `sdm845_aoss_resets[]` maps reset IDs to register offsets; assert and deassert write literal `1`/`0` and sleep 200–300 µs to cover six 32 kHz cycles; `.reset` is assert then deassert.

Dependencies/integration: Platform MMIO driver using OF match data for the per-SoC reset table; devm-registered provider with dense 1-cell IDs.

Risks/study notes: No status implementation is provided, so consumers only get control operations. Timing is fixed and hard-coded from the always-on clock domain assumption.
