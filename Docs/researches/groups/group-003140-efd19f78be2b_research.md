## `sources/bpf-next/drivers/reset/reset-qcom-pdc.c`
- Purpose: Qualcomm PDC global reset controller backed by a single MMIO regmap register; exposes SoC-specific reset IDs from `qcom,sdm845-pdc-global` and `qcom,sc7280-pdc-global`.
- Key symbols: `qcom_pdc_reset_map` maps reset ID to bit index; `qcom_pdc_reset_desc` supplies reset table + register offset; `qcom_pdc_control_assert/deassert()` set/clear the bit with `regmap_update_bits()`.
- Dependencies/integration: depends on DT binding enums from `qcom,sdm845-pdc.h`, `regmap`, platform MMIO mapping, and Linux reset-controller core; `device_get_match_data()` selects descriptor from OF match.
- Risks/study notes: no explicit bounds checks beyond `rcdev.nr_resets`; semantics are active-high reset bits; only one register per SoC variant is modeled, so later SoCs likely extend by adding a new descriptor, not logic changes.

## `sources/bpf-next/drivers/reset/reset-raspberrypi.c`
- Purpose: reset controller that delegates reset to Raspberry Pi firmware, currently only implementing VL805/xHCI reset on Pi 4.
- Key symbols: `rpi_reset_reset()` switches on `RASPBERRYPI_FIRMWARE_RESET_ID_USB`, sends `RPI_FIRMWARE_NOTIFY_XHCI_RESET` with hard-coded PCI address `0x100000`, then sleeps briefly for device startup.
- Dependencies/integration: requires parent firmware node, `devm_rpi_firmware_get()`, DT binding `raspberrypi,firmware-reset`, and reset core; exports one controller with `nr_resets = RASPBERRYPI_FIRMWARE_RESET_NUM_IDS`.
- Risks/study notes: only `.reset` is implemented, not separate assert/deassert; unsupported IDs return `-EINVAL`; driver correctness depends on closed firmware behavior and hard-wired PCI topology assumption.

## `sources/bpf-next/drivers/reset/reset-rzg2l-usbphy-ctrl.c`
- Purpose: Renesas RZ/G2L USB PHY reset controller for two PHY ports plus related power-ready/syscon plumbing and a child VBUS-regulator platform device.
- Key symbols: port reset bits in `RESET`; `rzg2l_usbphy_ctrl_assert/deassert/status()` manipulate per-port bits and shared PLL reset under a spinlock; `rzg2l_usbphy_ctrl_pwrrdy_init()` optionally acquires a syscon-backed `pwrrdy` regmap field from `renesas,sysc-pwrrdy`.
- Dependencies/integration: uses MMIO + regmap, external reset line `rstc`, runtime PM, OF match data flag `RZG2L_USBPHY_CTRL_PWRRDY`, and registers a secondary platform device `"rzg2l-usb-vbus-regulator"`.
- Risks/study notes: suspend warns if ports are still deasserted; `pwrrdy` mask must be 1 bit; teardown/error paths carefully reassert parent reset and disable PM, so regressions are likely around ordering between `pwrrdy`, PM, and external reset.

## `sources/bpf-next/drivers/reset/reset-rzv2h-usb2phy.c`
- Purpose: Renesas RZ/V2H(P) USB2 PHY reset controller driven entirely by regmap write sequences, plus auxiliary-device registration for a mux helper.
- Key symbols: `rzv2h_usb2phy_reset_of_data` packages `init_seq/assert_seq/deassert_seq`, status register/bit mask, and is selected by compatible string; assert/deassert are `regmap_multi_reg_write()` wrappers.
- Dependencies/integration: depends on regmap MMIO, shared deasserted reset from parent, runtime PM, one-reset-cell-less OF translation, and `__devm_auxiliary_device_create()` for `"vbenctl"` child mux registration.
- Risks/study notes: status path ignores `regmap_read()` error and returns bit comparison result regardless; only one reset line per device is exposed even though the underlying sequences touch multiple registers; sequencing correctness is entirely data-driven.

## `sources/bpf-next/drivers/reset/reset-scmi.c`
- Purpose: generic ARM SCMI reset controller adapter exposing SCMI reset domains through Linux reset-controller APIs.
- Key symbols: global `reset_ops` acquired from SCMI protocol, thin wrappers `scmi_reset_assert/deassert/reset()`, and `scmi_reset_probe()` setting `nr_resets` from `num_domains_get()`.
- Dependencies/integration: bound as an `scmi_driver` on `SCMI_PROTOCOL_RESET`; relies on firmware protocol handle rather than MMIO or DT-specific register descriptions.
- Risks/study notes: `reset_ops` is file-global rather than per-device, so multiple SCMI reset instances would share it; acceptable if protocol ops are invariant, but worth checking if multi-instance SCMI buses exist.

## `sources/bpf-next/drivers/reset/reset-simple.c`
- Purpose: reusable memory-mapped bitfield reset controller implementation used by many simple SoC reset blocks.
- Key symbols: `reset_simple_update()` computes bank/bit from reset ID and applies active-low semantics; `reset_simple_reset()` supports pulse-style reset when `reset_us` is set; exported `reset_simple_ops` is consumed by other drivers.
- Dependencies/integration: relies on `struct reset_simple_data` from `linux/reset/reset-simple.h`, MMIO resource size to derive default reset count, and OF match data for polarity/offset quirks.
- Risks/study notes: no explicit ID bounds checks inside ops, assuming reset core enforces `nr_resets`; status polarity is separately configurable with `status_active_low`, so consumers must not conflate control and readback polarity.

## `sources/bpf-next/drivers/reset/reset-sky1.c`
- Purpose: CIX Sky1/S5 reset controller using regmap-backed offset/bit tables for a very large set of subsystem resets.
- Key symbols: `sky1_src_signal` tables (`sky1_src_signals`, `sky1_src_fch_signals`) indexed by DT binding enums; `sky1_reset_set()` writes asserted state as zero and deasserted state as bit-set; `sky1_reset_status()` treats cleared bit as asserted.
- Dependencies/integration: depends on syscon/regmap via `device_node_to_regmap()`, DT binding headers for ID layout, and variant selection through OF match data.
- Risks/study notes: assert/deassert/reset helpers ignore `regmap_*` return values and always return success; active-low convention is hard-coded; compatible-to-variant mapping is non-obvious (`sky1-system-control` selects `variant_sky1_fch`, `sky1-s5-system-control` selects `variant_sky1`).

## `sources/bpf-next/drivers/reset/reset-socfpga.c`
- Purpose: early-init SoCFPGA reset registration for reset managers that must exist before normal platform driver probe, plus a dummy platform driver to satisfy device-link expectations later.
- Key symbols: `a10_reset_init()` manually reserves MMIO, maps it, offsets to module reset register (`altr,modrst-offset`, default `0x10`), and registers `reset_simple_ops`; `socfpga_reset_init()` scans matching DT nodes during init.
- Dependencies/integration: uses raw `request_mem_region()/ioremap()` and non-devm `reset_controller_register()` because it runs before regular driver model setup; later `reset_socfpga_driver` probe is intentionally empty.
- Risks/study notes: resource leak/error path is asymmetric (`ioremap` failure releases region, but successful registration never frees manual allocations); early init bypasses managed lifetimes by design.

## `sources/bpf-next/drivers/reset/reset-sunplus.c`
- Purpose: Sunplus SP7021 reset controller for hiword-mask registers, plus restart handler wired through reset ID 0.
- Key symbols: `sp_resets[]` maps logical reset IDs to packed register/bit positions; `sp_reset_update()` writes `(1 << (16+shift)) | (assert << shift)` to use hardware write-mask semantics; `sp_restart()` pulses reset 0 during system restart.
- Dependencies/integration: derives `nr_resets` from MMIO resource size and 16 bits per hiword-mask register, registers both reset controller and `SYS_OFF_MODE_RESTART` handler.
- Risks/study notes: `sp_resets[]` is sparse hardware knowledge encoded as data; if resource-derived `nr_resets` exceeds table length, logic would be unsafe, so valid DTS/resource sizing matters.

## `sources/bpf-next/drivers/reset/reset-sunxi.c`
- Purpose: Allwinner early reset controller initialization for reset blocks required before normal device probing.
- Key symbols: `sunxi_reset_init()` manually maps reset registers, sets `active_low = true`, and registers `reset_simple_ops`; `sun6i_reset_init()` walks matching DT nodes during early init.
- Dependencies/integration: like `reset-socfpga.c`, this is pre-platform-driver setup based on raw OF address parsing and manual MMIO mapping.
- Risks/study notes: unlike the SoCFPGA version, `ioremap` failure jumps straight to `err_alloc` without releasing previously requested memory region, so this early path appears leak-prone on failure.

## `sources/bpf-next/drivers/reset/reset-tenstorrent-atlantis.c`
- Purpose: Tenstorrent Atlantis PRCM reset controller exposed as an auxiliary driver for a regmap-owning parent device.
- Key symbols: `atlantis_reset_data` describes `(reg, bit, active_low)` per reset ID; `atlantis_rcpu_resets[]` currently models only the RCPU domain; `atlantis_reset_update()` applies active-low logic through `regmap_update_bits()`.
- Dependencies/integration: auxiliary match name `"atlantis_prcm.rcpu-reset"` passes `driver_data` pointer to reset table; regmap comes from parent with `dev_get_regmap()`.
- Risks/study notes: only assert/deassert ops exist, no status/reset; array is designated by DT binding reset enums and includes trailing holes if enum space is sparse, so `count = ARRAY_SIZE()` must match binding expectations exactly.

## `sources/bpf-next/drivers/reset/reset-th1520.c`
- Purpose: T-Head TH1520 reset controller family with multiple compatible strings for distinct register spaces/subsystems, each described by large static reset maps.
- Key symbols: `th1520_reset_map` pairs a bit mask with a register offset; different tables (`th1520_resets`, `_ap_`, `_dsp_`, `_misc_`, `_vi_`, `_vp_`) are selected via OF match data; assert clears bits, deassert sets bits.
- Dependencies/integration: MMIO is wrapped in a regmap; GPU-compatible `"thead,th1520-reset"` has special probe-time initialization that forces GPU reset bits asserted via `TH1520_GPU_RST_CFG_MASK`.
- Risks/study notes: the file is data-heavy and correctness hinges on enum-to-table alignment from `thead,th1520-reset.h`; no status op exists; any sparse enum holes still count toward `nr_resets = ARRAY_SIZE(table)`.

## `sources/bpf-next/drivers/reset/reset-ti-sci.c`
- Purpose: TI SCI-backed reset controller translating Linux reset requests into TI system-controller reset state reads/modifies/writes.
- Key symbols: `ti_sci_reset_control` stores `(dev_id, reset_mask)` per consumer-derived reset; `ti_sci_reset_of_xlate()` allocates one control object per phandle args pair and stores it in an `idr`; `ti_sci_reset_set()` performs serialized RMW via TI SCI ops.
- Dependencies/integration: requires DT consumers to specify two reset cells `(device-id, bitmask)`; uses `devm_ti_sci_get_handle()`, persistent `idr`, and non-devm `reset_controller_register()/unregister()`.
- Risks/study notes: `of_xlate` allocates new control objects each time a spec is translated, so repeated lookups could create multiple IDs for the same underlying reset tuple; there is no deduplication.

## `sources/bpf-next/drivers/reset/reset-ti-syscon.c`
- Purpose: generic TI syscon/regmap reset driver where DT property `ti,reset-bits` fully describes assert/deassert/status register locations and semantics.
- Key symbols: `ti_syscon_reset_control` holds six register/bit fields plus flags (`ASSERT_SET`, `STATUS_NONE`, etc. from DT binding header); probe parses the property in 7-cell groups into a control array.
- Dependencies/integration: parent OF node must be a syscon; control semantics are entirely data-driven and use `regmap_write_bits()` / `regmap_read()`.
- Risks/study notes: malformed DT description is a hard failure; no custom `of_xlate`, so reset IDs are positional indexes into the parsed array; study the binding flags carefully because polarity is encoded there, not in driver logic.

## `sources/bpf-next/drivers/reset/reset-tn48m.c`
- Purpose: Delta TN48M CPLD reset controller using a parent regmap and polling for reset completion.
- Key symbols: `tn48m_resets[]` maps reset IDs to bits in `TN48M_RESET_REG`; `tn48m_control_reset()` clears a bit then polls until it becomes set again, suggesting hardware self-clears/reset-complete behavior is inverted from control request.
- Dependencies/integration: regmap is inherited from parent device; only `.reset` and `.status` are exposed, with `status()` returning `1` when bit is clear.
- Risks/study notes: `tn48m_control_reset()` ignores the return value of `regmap_update_bits()` before polling; status semantics are slightly counterintuitive because bit-set means not in reset.

## `sources/bpf-next/drivers/reset/reset-tps380x.c`
- Purpose: GPIO-backed reset controller for TI TPS3801 voltage supervisor/reset chips, modeling the chip as a single reset line with required reset pulse duration.
- Key symbols: `tps380x_reset_assert()` drives reset GPIO high; `deassert()` drives low then sleeps `reset_ms`; per-compatible timing data is provided via `tps380x_reset_devdata`.
- Dependencies/integration: requires `"reset"` GPIO from firmware and zero-cell OF reset spec; only `ti,tps3801` is supported in current match table.
- Risks/study notes: driver uses `max_reset_ms` unconditionally rather than typ/min; there is no status op and no multi-line support, so it is intentionally minimal.

## `sources/bpf-next/drivers/reset/reset-uniphier-glue.c`
- Purpose: UniPhier “glue layer” reset block that depends on enabling a small set of clocks and deasserting named shared resets before exposing a simple active-low MMIO reset controller.
- Key symbols: `uniphier_glue_reset_soc_data` lists required clock/reset names per compatible; probe bulk-enables clocks, bulk-gets shared-deasserted resets, then registers `reset_simple_ops` on its own MMIO block.
- Dependencies/integration: integrates with clock framework, reset framework, and reuse of `reset_simple_data`; variants cover USB3 and AHCI glue blocks across SoCs.
- Risks/study notes: preconditions (clock enable + upstream reset deassert) are part of the contract; the local controller then only manages bits in its resource window.

## `sources/bpf-next/drivers/reset/reset-uniphier.c`
- Purpose: main UniPhier reset controller driver covering system, MIO/SD, peripheral, and analog reset domains across many SoCs via static reg/bit tables.
- Key symbols: `uniphier_reset_data` tuples `(id, reg, bit, flags)` terminated by `UNIPHIER_RESET_END`; `UNIPHIER_RESETX` marks active-low entries; ops linearly scan the table for a matching ID and then `regmap_write_bits()` / `regmap_read()`.
- Dependencies/integration: parent node must be a syscon; OF match selects a per-compatible table; `nr_resets` is computed as `max(id)+1`, allowing sparse ID spaces.
- Risks/study notes: linear search per operation is simple but table-size dependent; active-low inversion is done on the written/read value, not by separate control/status flags.

## `sources/bpf-next/drivers/reset/reset-zynq.c`
- Purpose: Xilinx Zynq reset controller backed by syscon SLCR registers.
- Key symbols: bank/bit computed from ID using `BITS_PER_LONG`; assert sets the bit, deassert writes `~BIT(offset)` through `regmap_update_bits()`, status reads raw register bit.
- Dependencies/integration: syscon regmap is resolved from `syscon` phandle; resource `start` is used as register offset into the syscon address space, while resource size determines exposed reset count.
- Risks/study notes: using `~BIT(offset)` as update value relies on `regmap_update_bits()` masking behavior; driver is built-in and assumes 32/64-bit `BITS_PER_LONG` layout matches hardware banking expectations.

## `sources/bpf-next/drivers/reset/reset-zynqmp.c`
- Purpose: ZynqMP/Versal/Versal Net firmware-mediated reset controller using platform-management firmware APIs.
- Key symbols: `zynqmp_reset_soc_data` defines base firmware reset ID and reset count; assert/deassert/reset all call `zynqmp_pm_reset_assert()` with different actions; one-cell OF spec maps directly to local ID.
- Dependencies/integration: entirely firmware-backed via `xlnx-zynqmp` interface; OF match switches between ZynqMP and Versal reset spaces/counts.
- Risks/study notes: no validation in `of_xlate()` beyond returning `args[0]`; correctness depends on firmware ID numbering matching `reset_id + local_id`.

## `sources/bpf-next/drivers/reset/spacemit/Kconfig`
- Purpose: Kconfig menu for SpacemiT reset support, split into common auxiliary infrastructure plus K1/K3 SoC drivers.
- Key symbols/config: `RESET_SPACEMIT_COMMON` selects `AUXILIARY_BUS`; `RESET_SPACEMIT_K1` and `RESET_SPACEMIT_K3` depend on corresponding CCU drivers and default to those symbols.
- Dependencies/integration: reset drivers are tightly coupled to SpacemiT CCU providers rather than standalone platform devices.
- Risks/study notes: K1/K3 reset support is effectively gated by clock-controller availability, reflecting the shared parent/auxiliary-device architecture.

## `sources/bpf-next/drivers/reset/spacemit/Makefile`
- Purpose: build wiring for SpacemiT reset objects.
- Key symbols/config: common code is emitted as `reset-spacemit-common.o`; K1 and K3 variant drivers each build as separate objects when enabled.
- Dependencies/integration: common object is independently selectable because K1/K3 `select` it from Kconfig.
- Risks/study notes: no composite module; linkage model assumes variant drivers import common exported probe symbol.

## `sources/bpf-next/drivers/reset/spacemit/reset-spacemit-common.c`
- Purpose: shared implementation for SpacemiT CCU-backed reset controllers exposed as auxiliary devices.
- Key symbols: `spacemit_reset_update()` uses per-reset `assert_mask`/`deassert_mask` from `ccu_reset_data` and writes both bits atomically with `regmap_update_bits()`; `spacemit_reset_probe()` unwraps parent `spacemit_ccu_adev` to obtain regmap.
- Dependencies/integration: depends on `<soc/spacemit/ccu.h>` types and the local header; exports `spacemit_reset_probe` in namespace `"RESET_SPACEMIT"` for K1/K3 auxiliary drivers.
- Risks/study notes: no status/reset op; behavior is fully data-driven, so mixed “assert uses one bit, deassert uses another” hardware is supported.

## `sources/bpf-next/drivers/reset/spacemit/reset-spacemit-common.h`
- Purpose: shared data-model/header for SpacemiT reset drivers.
- Key symbols: `struct ccu_reset_data { offset, assert_mask, deassert_mask }`, controller wrapper `ccu_reset_controller`, and convenience macro `RESET_DATA(...)`.
- Dependencies/integration: included by common code and SoC variant tables; probe prototype is shared across auxiliary drivers.
- Risks/study notes: the abstraction assumes regmap-backed registers and per-reset masks only; no room for per-reset status or timing quirks in current design.

## `sources/bpf-next/drivers/reset/spacemit/reset-spacemit-k1.c`
- Purpose: SpacemiT K1 reset tables and auxiliary-driver registration for multiple CCU subdomains (`mpmu`, `apbc`, `apmu`, `rcpu`, `rcpu2`, `apbc2`).
- Key symbols: large static `ccu_reset_data` arrays keyed by DT binding reset IDs; `K1_AUX_DEV_ID()` maps auxiliary device names like `"spacemit_ccu.k1-apmu-reset"` to the table pointer consumed by common probe.
- Dependencies/integration: depends on K1 syscon register-offset headers and the common exported `spacemit_reset_probe`.
- Risks/study notes: correctness is almost entirely in the tables; some resets use assert-only or deassert-only masks, so study hardware clock/reset register semantics before modifying entries.

## `sources/bpf-next/drivers/reset/spacemit/reset-spacemit-k3.c`
- Purpose: SpacemiT K3 variant of the same auxiliary/regmap reset framework, covering `mpmu`, `apbc`, `apmu`, and `dciu`.
- Key symbols: K3-specific `ccu_reset_data` arrays and `K3_AUX_DEV_ID()` names like `"spacemit_ccu.k3-apmu-reset"`; many entries use deassert-mask-only semantics.
- Dependencies/integration: same common probe path and namespace import as K1, but with K3 syscon register constants and K3 reset binding enums.
- Risks/study notes: table density is high and spans CPU power/reset controls, I/O, display, PCIe, etc.; binding alignment and register constant provenance are the main review targets.

## `sources/bpf-next/drivers/reset/starfive/Kconfig`
- Purpose: Kconfig for StarFive reset drivers.
- Key symbols/config: hidden base symbol `RESET_STARFIVE_JH71X0`; JH7100 is built-in style and depends on `ARCH_STARFIVE || COMPILE_TEST`; JH7110 depends on `CLK_STARFIVE_JH7110_SYS` and selects `AUXILIARY_BUS`.
- Dependencies/integration: JH7110 reset support is architected as an auxiliary child of the clock driver, unlike JH7100.
- Risks/study notes: `bool` rather than `tristate`, so these drivers are not modular.

## `sources/bpf-next/drivers/reset/starfive/Makefile`
- Purpose: build wiring for StarFive reset code.
- Key symbols/config: shared core `reset-starfive-jh71x0.o` plus SoC-specific `jh7100` and `jh7110` frontends.
- Dependencies/integration: both SoC drivers reuse the common registration helper.
- Risks/study notes: the split implies SoC files mostly define register layout and attach point, not core logic.

## `sources/bpf-next/drivers/reset/starfive/reset-starfive-jh7100.c`
- Purpose: JH7100-specific frontend over the shared JH71x0 reset core.
- Key symbols: assert/status register offsets, `jh7100_reset_asserted[4]` bitmap describing which status bits read as `1` when asserted (exceptions to the default inverted-status convention), and probe calling `reset_starfive_jh71x0_register()`.
- Dependencies/integration: uses DT binding reset IDs from `starfive-jh7100.h` and built-in probe helper `builtin_platform_driver_probe`.
- Risks/study notes: the `asserted[]` table is subtle but essential; status interpretation is not uniform across lines.

## `sources/bpf-next/drivers/reset/starfive/reset-starfive-jh7110.c`
- Purpose: JH7110 auxiliary reset driver that instantiates multiple reset domains from a parent clock/reset provider base mapping.
- Key symbols: `jh7110_reset_info` supplies `nr_resets` and per-domain assert/status offsets for `sys`, `aon`, `stg`, `isp`, and `vout`; probe unwraps `jh71x0_reset_adev` and reuses `reset_starfive_jh71x0_register()`.
- Dependencies/integration: auxiliary device names are emitted by the JH7110 system clock driver; shared helper gets parent OF node rather than auxiliary node.
- Risks/study notes: no per-domain asserted-bitmap is provided (`NULL`), so shared core uses default non-inverted status handling.

## `sources/bpf-next/drivers/reset/starfive/reset-starfive-jh71x0.c`
- Purpose: shared StarFive JH71x0 reset-controller implementation handling assert/deassert/reset/status with register polling.
- Key symbols: `jh71x0_reset_update()` performs RMW under spinlock, writes assert register bit, then polls corresponding status bit with `readl_poll_timeout_atomic()` until expected state; optional `asserted[]` inverts status meaning per bit.
- Dependencies/integration: reusable helper `reset_starfive_jh71x0_register()` is exported for both platform and auxiliary frontends.
- Risks/study notes: comment notes deassert can hang if associated clock is gated; 1 ms poll timeout is fixed; status behavior depends heavily on whether `asserted` is NULL.

## `sources/bpf-next/drivers/reset/starfive/reset-starfive-jh71x0.h`
- Purpose: public prototype for the StarFive shared registration helper.
- Key symbols: `reset_starfive_jh71x0_register(...)` takes device, OF node, assert/status bases, optional asserted bitmap, reset count, and owner module.
- Dependencies/integration: consumed by both JH7100 and JH7110 frontends.
- Risks/study notes: header intentionally exposes only the registration API, not internal structs.

## `sources/bpf-next/drivers/reset/sti/Kconfig`
- Purpose: minimal Kconfig gate for STi reset support.
- Key symbols/config: `STIH407_RESET` is available under `ARCH_STI || COMPILE_TEST`.
- Dependencies/integration: no user-visible submenu; intended for built-in SoC support.
- Risks/study notes: only STiH407 is represented here.

## `sources/bpf-next/drivers/reset/sti/Makefile`
- Purpose: build list for STi reset support.
- Key symbols/config: enabling `CONFIG_STIH407_RESET` builds both SoC description file `reset-stih407.o` and shared syscfg core `reset-syscfg.o`.
- Dependencies/integration: reflects a two-layer design: generic syscfg engine plus SoC-specific channel tables.
- Risks/study notes: both objects are always linked together for the symbol.

## `sources/bpf-next/drivers/reset/sti/reset-stih407.c`
- Purpose: STiH407-specific syscfg reset/powerdown definitions, expressed as tables consumed by the generic `reset-syscfg` probe.
- Key symbols: macros like `STIH407_PDN_0`, `STIH407_SRST_CORE`, and large channel arrays for powerdown, softreset, and PicoPHY reset; each controller variant sets `wait_for_ack`/`active_low` policy.
- Dependencies/integration: uses DT binding reset IDs from `stih407-resets.h`, syscfg compatible strings naming the backing syscon blocks, and registers a platform driver at `arch_initcall`.
- Risks/study notes: the hardware model distinguishes powerdowns with ack polling from soft resets without ack; most behavior is table-driven, so review should focus on correct compatible/register/bit pairing.

## `sources/bpf-next/drivers/reset/sti/reset-syscfg.c`
- Purpose: generic reset controller for scattered syscfg regmap fields, optionally with ack polling.
- Key symbols: per-channel `regmap_field *reset` and optional `*ack`; `syscfg_reset_program_hw()` writes reset bit with optional active-low inversion and polls ack field when configured; `syscfg_reset_controller_register()` resolves each channel’s syscon by compatible string.
- Dependencies/integration: sits beneath STiH407 and any similar syscfg-based reset providers; uses plain `reset_controller_register()` rather than devm.
- Risks/study notes: control channels may live in different syscon regmaps within one controller; lack of remove path means lifetime is assumed system-long.

## `sources/bpf-next/drivers/reset/sti/reset-syscfg.h`
- Purpose: declarative interface for syscfg-based reset controllers.
- Key symbols: `syscfg_reset_channel_data`, helper macros `_SYSCFG_RST_CH` / `_NO_ACK`, and `syscfg_reset_controller_data` with `wait_for_ack` and `active_low`.
- Dependencies/integration: included by SoC description files like `reset-stih407.c`.
- Risks/study notes: channel descriptions key off syscon compatible strings, so bindings must guarantee those syscon nodes exist and are unique.

## `sources/bpf-next/drivers/reset/tegra/Kconfig`
- Purpose: Kconfig toggle for Tegra BPMP reset support.
- Key symbols/config: `RESET_TEGRA_BPMP` defaults to `TEGRA_BPMP` and is visible for `COMPILE_TEST`.
- Dependencies/integration: reset controller is part of BPMP support rather than a standalone platform device.
- Risks/study notes: `bool` scope means built-in only.

## `sources/bpf-next/drivers/reset/tegra/Makefile`
- Purpose: build wiring for the Tegra BPMP reset adapter.
- Key symbols/config: `reset-bpmp.o` is built when `CONFIG_RESET_TEGRA_BPMP` is enabled.
- Dependencies/integration: single-file implementation.
- Risks/study notes: no separate common layer.

## `sources/bpf-next/drivers/reset/tegra/reset-bpmp.c`
- Purpose: reset-controller front-end layered onto the Tegra BPMP mailbox protocol.
- Key symbols: `tegra_bpmp_reset_common()` formats `MRQ_RESET` requests with command + reset ID, sends them via `tegra_bpmp_transfer()`, and maps BPMP nonzero `rx.ret` to `-EINVAL`; `tegra_bpmp_init_resets()` installs ops into the existing `struct tegra_bpmp`.
- Dependencies/integration: tightly integrated with BPMP core structs/ABI; no probe function because BPMP core calls `tegra_bpmp_init_resets()`.
- Risks/study notes: no status op; only reset/assert/deassert are supported, and transport/message layout must stay ABI-compatible with BPMP firmware.

## `sources/bpf-next/drivers/rpmsg/Kconfig`
- Purpose: RPMsg subsystem Kconfig for core bus and transport/device drivers.
- Key symbols/config: `RPMSG` core, `RPMSG_CHAR`, `RPMSG_CTRL`, `RPMSG_NS`, MediaTek SCP, Qualcomm GLINK/SMD, and virtio transports; several symbols auto-select `RPMSG`.
- Dependencies/integration: defines the feature surface exposed by `drivers/rpmsg/*`; Qualcomm GLINK has an internal hidden umbrella `RPMSG_QCOM_GLINK`.
- Risks/study notes: `RPMSG_CTRL` depends on `RPMSG_CHAR` being enabled or absent; transport symbols encode external subsystem dependencies like `MAILBOX`, `QCOM_SMEM`, `VIRTIO`.

## `sources/bpf-next/drivers/rpmsg/Makefile`
- Purpose: build wiring for RPMsg core, control/char devices, and transport backends.
- Key symbols/config: `qcom_glink.o` is composed from `qcom_glink_native.o` and `qcom_glink_ssr.o`; `CFLAGS_qcom_glink_native.o := -I$(src)` exposes local headers for trace/native code.
- Dependencies/integration: object composition mirrors transport layering; core bus is always `rpmsg_core.o` when `CONFIG_RPMSG`.
- Risks/study notes: GLINK native code is shared by multiple frontends (`rpm`, `smem`) through the composite object.

## `sources/bpf-next/drivers/rpmsg/mtk_rpmsg.c`
- Purpose: MediaTek SCP RPMsg transport built around IPI registration rather than shared vrings, integrated as an `rproc_subdev`.
- Key symbols: `mtk_rpmsg_rproc_subdev` manages endpoint registration, ns endpoint, and dynamically discovered channels; `__mtk_create_ept()` binds an RPMsg endpoint to a MediaTek IPI ID; `mtk_rpmsg_ns_cb()` turns name-service announcements into `rpmsg_device` registrations.
- Dependencies/integration: depends on platform-specific `mtk_rpmsg_info` callbacks (`register_ipi`, `send_ipi`, etc.), remoteproc subdevice lifecycle (`prepare/stop/unprepare`), and RPMsg core helpers.
- Risks/study notes: dynamic channels are tracked in a mutex-protected list and registered asynchronously via workqueue; correctness hinges on cleanup ordering in `stop()` to avoid late device creation after teardown.

## `sources/bpf-next/drivers/rpmsg/qcom_glink_native.c`
- Purpose: main Qualcomm GLINK transport implementation for RPMsg, handling wire protocol negotiation, channel lifecycle, RX intents, fragmentation, flow control, and RPMsg device/endpoint bridging.
- Key symbols: `qcom_glink` transport state with RX/TX pipes and channel IDRs; `glink_channel` tracks local/remote channel IDs, RPMsg endpoint, intent trees, completions, and per-channel work; protocol handlers cover `VERSION`, `OPEN/CLOSE`, `INTENT`, `TX_DATA`, `READ_NOTIF`, and `SIGNALS`.
- Dependencies/integration: transport-agnostic FIFO abstraction comes from `struct qcom_glink_pipe`; file exports `qcom_glink_native_probe/remove/rx()` for concrete frontends, integrates with RPMsg core, ctrl device creation, DT child matching, sysfs attribute groups, and local tracepoints.
- Risks/study notes: this is highly stateful concurrency-heavy code. Important areas are IDR lifetime/refcount symmetry, intent allocation/reuse, blocking TX wakeups via `READ_NOTIF`, and remote/local open-close races. Intentless mode is a distinct execution path that bypasses advertised receive intents and uses a synthetic buffer. Several waits use fixed timeouts; teardown explicitly aborts TX and pending intent requests.

## `sources/bpf-next/drivers/rpmsg/qcom_glink_native.h`
- Purpose: public transport-facing API for GLINK native core plus FIFO pipe abstraction.
- Key symbols: feature bits (`GLINK_FEATURE_INTENT_REUSE`, `...MIGRATION`, `...TRACER_PKT`), `struct qcom_glink_pipe` callbacks for FIFO operations, and exported probe/remove/rx entry points.
- Dependencies/integration: included by concrete GLINK frontends that provide RX/TX pipes and call into native core.
- Risks/study notes: header intentionally hides channel internals; backends must satisfy FIFO semantics assumed by the core, especially `avail/peek/advance/write/kick` behavior under concurrent RX/TX.
