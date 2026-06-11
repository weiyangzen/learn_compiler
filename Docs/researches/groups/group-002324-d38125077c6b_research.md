## `sources/bpf-next/drivers/mmc/host/sdhci-pci-dwc-mshc.c`
- Purpose: PCI glue for Synopsys DWC_MSHC SDHCI controllers, mainly overriding clock programming for high-speed modes.
- Important symbols: `sdhci_snps_set_clock()` disables vendor software RX tuning, uses vendor pointer register `SDHCI_VENDOR_PTR_R`, and for clocks above 52 MHz drives MMCM registers (`SDHC_MMCM_DIV_REG`, `SDHC_MMCM_CLKFBOUT`) plus `SDHC_CCLK_MMCM_RST`; `sdhci_snps_ops` only overrides clocking and reuses generic SDHCI/PPCI helpers.
- Dependencies/integration: depends on core `sdhci_*` helpers from `sdhci.h` and PCI integration types from `sdhci-pci.h`; exported as `const struct sdhci_pci_fixes sdhci_snps` for device-table binding elsewhere.
- Risks/study notes: high-speed clocking is hard-coded to 100 MHz or “else 200 MHz”, so unsupported intermediate rates would silently map to the 200 MHz path; note the vendor pointer indirection and MMCM side effects when comparing against generic SDHCI clock flow.

## `sources/bpf-next/drivers/mmc/host/sdhci-pci-gli.c`
- Purpose: large vendor driver for several Genesys Logic PCIe SDHCI variants: `GL9750`, `GL9755`, `GL9763E`, and `GL9767`, including SD/UHS, UHS2, CQE, HS400 ES, SD Express, PLL/SSC tuning, MSI, and PM quirks.
- Important symbols/configuration: `gl9750_*` and `gl9755_*` handle write-test gate enable/disable, PLL/SSC programming, and tuning fallback; `gl9767_*` adds VHS access mode switching, UHS2 PHY reset, SD Express init, debounce/card-event handling, and low-power negotiation; `gl9763e_*` adds eMMC-only caps, CQHCI ops, HS400 enhanced strobe, and runtime/system PM; file-local `sdhci_ops`/`sdhci_pci_fixes` instances define per-chip behavior.
- Dependencies/integration: uses `FIELD_PREP/GET`, PCI config space APIs, SDHCI core, `sdhci-cqhci.h`, `cqhci.h`, and `sdhci-uhs2.h`; integrates through `probe_slot`, optional `add_host/remove_host`, PM callbacks, and chip-specific `sdhci_pci_fixes` exports.
- Risks: extensive magic register programming with many undocumented timing values; multiple state machines are coupled (`WT` gate, `VHS` read/write mode, internal clock stability, UHS2 reset, CQE enablement), so ordering bugs are plausible; several paths intentionally stretch timing beyond spec due to silicon behavior.
- Study notes: trace by chip family, not by function name; compare `set_clock`, `reset`, `set_power`, and `probe_slot` for each device, then follow the matching `sdhci_*_ops` table to see what the core will actually call.

## `sources/bpf-next/drivers/mmc/host/sdhci-pci-o2micro.c`
- Purpose: BayHub/O2Micro PCI SDHCI glue with heavy vendor-register setup, custom tuning, DLL recovery, MSI enablement, and SD Express handling for multiple device IDs.
- Important symbols/configuration: `struct o2_host` tracks `dll_adjust_count`; `sdhci_o2_execute_tuning()` implements hardware tuning plus DLL-shift recovery via `sdhci_o2_dll_recovery()` and temporarily downgrades 8-bit tuning to 4-bit; `sdhci_pci_o2_set_clock()` rewrites PLL/base-clock settings and DLL source selection; `sdhci_pci_o2_probe()`/`probe_slot()` contain per-device register recipes and capability quirks.
- Dependencies/integration: built on SDHCI PCI core types from `sdhci-pci.h`; uses PCI config space, SDHCI core, MMC ops overrides (`execute_tuning`, `get_cd`, `init_sd_express`), and exports `const struct sdhci_pci_fixes sdhci_o2`.
- Risks: many vendor writes require WP unlock/lock sequencing, making failure paths sensitive; DLL lock detection semantics are non-obvious and even polled for unstable toggling; per-device branches materially change capabilities and signaling assumptions.
- Study notes: separate “global probe-time PCI programming” from “per-request/per-clock runtime behavior”; the `dmdn_table` and PLL-related constants are central to understanding the recovery path.

## `sources/bpf-next/drivers/mmc/host/sdhci-pci.h`
- Purpose: shared PCI SDHCI definitions: device IDs, match macros, per-chip fixup interface, and runtime container structs for PCI SDHCI hosts.
- Important symbols/configuration: `SDHCI_PCI_DEVICE`, `SDHCI_PCI_SUBDEVICE`, and `SDHCI_PCI_DEVICE_CLASS` build PCI ID table entries tied to `sdhci_<cfg>` fixup structs; `struct sdhci_pci_fixes` is the main extension surface for vendor drivers; `struct sdhci_pci_slot` and `struct sdhci_pci_chip` hold host/chip state; `sdhci_pci_priv()` exposes per-slot private storage.
- Dependencies/integration: consumed by all PCI-specific glue files; forward-declares `sdhci_pci_uhs2_add_host`, `sdhci_pci_resume_host`, `sdhci_pci_enable_dma`, and extern fixup tables.
- Risks/study notes: the `driver_data = &(sdhci_##cfg)` convention means symbol naming must match precisely; many behaviors are optional function pointers, so understanding a concrete controller requires following which callbacks its `fixes` table populates.

## `sources/bpf-next/drivers/mmc/host/sdhci-pic32.c`
- Purpose: platform SDHCI driver for Microchip PIC32 SoCs using the common `sdhci-pltfm` helper plus PIC32-specific bus-width and shared-bus handling.
- Important symbols/configuration: `struct pic32_sdhci_priv` stores `sys_clk`/`base_clk`; `pic32_sdhci_set_bus_width()` applies an erratum workaround by forcing `SDHCI_CTRL_CDSSEL`; `pic32_sdhci_get_ro()` always reports writable because WP is unstable; `pic32_sdhci_shared_bus()` selects first shared clock/IRQ pins when slot type indicates shared bus.
- Dependencies/integration: uses `sdhci_pltfm_init()`, `sdhci_add_host()`, `mmc_of_parse()`, clocks, optional platform DMA setup hook, and OF match `"microchip,pic32mzda-sdhci"`; registers a standalone platform driver.
- Risks: probe error paths do not call `sdhci_pltfm_remove()`/free host explicitly, relying on managed resources and core cleanup conventions; hardware behavior is partly inferred from caps bits and errata-specific control-bit forcing.
- Study notes: compare with `sdhci-pltfm.c` to see what the helper provides versus what PIC32 overrides locally.

## `sources/bpf-next/drivers/mmc/host/sdhci-pltfm.c`
- Purpose: generic helper layer for platform SDHCI drivers: init, add/remove host, property parsing, default ops, and shared suspend/resume helpers.
- Important symbols/configuration: `sdhci_pltfm_clk_get_max_clock()`, default `sdhci_pltfm_ops`, `sdhci_get_property()` for firmware/device-property quirks, `sdhci_pltfm_init()` for resource mapping plus host allocation, and `sdhci_pltfm_suspend()/resume()` for clock-gated PM.
- Dependencies/integration: used by many platform glue drivers through `sdhci_pltfm_init*`; depends on generic property APIs and, conditionally, legacy PPC machine detection for WP inversion compatibility.
- Risks: property parsing mutates quirks directly, so board DT properties materially alter host semantics; `clock-frequency` is stored in `pltfm_host->clock` but this file does not enforce its use, leaving behavior to child drivers.
- Study notes: this is the baseline to read before any platform-specific `sdhci-*.c`; it explains the common host/private layout and default callback set.

## `sources/bpf-next/drivers/mmc/host/sdhci-pltfm.h`
- Purpose: public header for the platform helper layer, defining shared data structures, helper prototypes, and optional big-endian byte-swap accessors.
- Important symbols/configuration: `struct sdhci_pltfm_data`, `struct sdhci_pltfm_host`, `sdhci_pltfm_priv()`, and the `sdhci_be32bs_*` accessors which preserve transfer-mode/command write coupling through `xfer_mode_shadow`.
- Dependencies/integration: included by platform drivers like PIC32/PXA/ST/SPRD; exports PM ops and init/remove APIs from `sdhci-pltfm.c`.
- Risks/study notes: the big-endian accessors have non-trivial write semantics for `SDHCI_TRANSFER_MODE` and `SDHCI_COMMAND`; any driver using them must understand that writes are intentionally coalesced.

## `sources/bpf-next/drivers/mmc/host/sdhci-pxav2.c`
- Purpose: Marvell PXA v1/v2 SDHCI platform glue with platform-data/DT parsing, clock-gating/reset quirks, SDIO errata workaround, and variant-specific ops.
- Important symbols/configuration: `struct sdhci_pxav2_host` holds saved SDIO request and optional pinctrl states; `pxav2_reset()` reapplies clock-delay and clock-gating policy after full reset; `pxav1_request_done()` issues a dummy CMD0 using GPIO-repurposed CMD pin as an SDIO silicon workaround; `pxav2_variant`/`pxav1_variant` choose ops and quirks by compatible string.
- Dependencies/integration: uses `sdhci_pltfm_init()`, PXA platform data (`pxa_sdhci.h`), optional DT-derived `sdhci_pxa_platdata`, and common PM ops from `sdhci_pltfm_pmops`; registered as platform driver `"sdhci-pxav2"`.
- Risks: the SDIO workaround intentionally delays request completion until a fabricated CMD0 interrupt arrives, so IRQ/pinctrl interactions are subtle; probe enables clocks via managed helpers and returns directly on errors, so lifetime assumptions are important.
- Study notes: separate pxav1-only SDIO behavior from pxav2 generic behavior; the `variant` table is the real dispatch point.

## `sources/bpf-next/drivers/mmc/host/sdhci-pxav3.c`
- Purpose: Marvell PXA v3 / Armada 38x SDHCI driver with runtime PM, MBUS window programming, errata-specific UHS signaling updates, and optional pinctrl switching for high-speed modes.
- Important symbols/configuration: `struct sdhci_pxa` stores IO/core clocks, pinctrl states, and optional `sdio3_conf_reg`; `mv_conf_mbus_windows()` programs DRAM windows for DMA reachability; `armada_38x_quirks()` patches capability bits and optional SDIO3 config mapping; `pxav3_gen_init_74_clocks()`, `pxav3_set_uhs_signaling()`, and `pxav3_set_power()` provide notable non-default host behavior.
- Dependencies/integration: built on `sdhci-pltfm`, `pxa_sdhci.h`, OF matching for `"mrvl,pxav3-mmc"` and `"marvell,armada-380-sdhci"`, plus runtime PM and MBUS APIs.
- Risks: capability bits are deliberately overridden due to errata, so register dumps alone may mislead; clock/pinctrl switching is tied to requested frequency and UHS mode; runtime PM must stay synchronized with host/core clock enables.
- Study notes: Armada-specific quirks are layered on top of generic pxav3 behavior, so follow probe order carefully: helper init, clock enable, errata patching, OF parse, pinctrl, runtime PM, add_host.

## `sources/bpf-next/drivers/mmc/host/sdhci-s3c.c`
- Purpose: Samsung S3C/Exynos SDHCI glue handling multi-source bus clocks, SoC-specific control registers, runtime PM, and DT/platform-data card-detect policy.
- Important symbols/configuration: `struct sdhci_s3c` stores multiple bus clocks and current source; `sdhci_s3c_set_clock()` chooses the best clock source/divider and reprograms Samsung-specific control registers; `sdhci_cmu_*` variants handle non-standard divider hardware; `sdhci_s3c_parse_dt()` derives `cd_type` and `max_width`; driver data selects `no_divider` and ops for Exynos4.
- Dependencies/integration: uses plain `sdhci_alloc_host()` rather than `sdhci-pltfm`; integrates with platform data `mmc-sdhci-s3c.h`, OF matches, runtime PM, and MMC OF parsing.
- Risks: clock selection logic spans multiple external clock providers and Samsung-private registers, so mismatched DT clock topology can break timing; card-detect and power-management behavior diverge depending on `cd_type`; some assignments use `host->mmc->caps = MMC_CAP_NONREMOVABLE` instead of OR-ing, which is worth checking in context.
- Study notes: understand the two clock models separately: classic divided sources versus CMU-managed “no divider” variants.

## `sources/bpf-next/drivers/mmc/host/sdhci-spear.c`
- Purpose: small ST SPEAr platform SDHCI driver with minimal customization beyond clock handling and optional GPIO-based card detect.
- Important symbols/configuration: `struct spear_sdhci` stores one clock; local `sdhci_pltfm_ops` just reuses generic SDHCI callbacks; probe fixes clock to 50 MHz, requests optional CD GPIO via `mmc_gpiod_request_cd()`, and marks ADMA broken.
- Dependencies/integration: direct use of `sdhci_alloc_host()`/`sdhci_add_host()` without the `sdhci-pltfm` helper; OF match is `"st,spear300-sdhci"`; simple sleep PM disables/enables the clock around core suspend/resume.
- Risks/study notes: intentionally very thin wrapper, so most behavior is inherited from core SDHCI; the driver name is generic `"sdhci"`, which may matter when reading logs or platform-driver registration tables.

## `sources/bpf-next/drivers/mmc/host/sdhci-sprd.c`
- Purpose: Spreadtrum/Unisoc platform SDHCI driver with custom register access rules, PHY DLL management, timing-delay tuning, regulator-based voltage switching, hardware queue support, and runtime PM.
- Important symbols/configuration: `struct sdhci_sprd_host` stores clocks, pinctrl states, base rate, backed-up flags, and per-timing PHY delays; overridden accessors mask unsupported registers and preserve vendor-only `SDHCI_HW_RESET_CARD`; `sdhci_sprd_set_clock()` manages divider programming and optional PHY DLL enable above 52 MHz; `sdhci_sprd_tuning()` scans 0..255 delay values to find the widest valid window for SD HS command/data tuning; `sdhci_sprd_request[_atomic]()` selectively disables Auto-CMD23 when ARGUMENT2 stuff bits would be incompatible.
- Dependencies/integration: built on `sdhci-pltfm`, MMC HSQ (`mmc_hsq.h`), regulators, pinctrl, DT phy-delay properties, and runtime PM; overrides many `mmc_host_ops` beyond standard `sdhci_ops`.
- Risks: vendor semantics diverge from SDHCI spec in reset and register writability, making generic helpers unsafe unless wrapped; tuning depends on DT-provided delay bytes and custom DLL state; voltage switching is split between regulator control and pinctrl state changes, then followed by controller reset.
- Study notes: this file is best read in three layers: register accessor quirks, clock/DLL/PHY timing control, then MMC request-path changes (`request`, `request_atomic`, HSQ, tuning hooks).

## `sources/bpf-next/drivers/mmc/host/sdhci-st.c`
- Purpose: STMicroelectronics SoC SDHCI glue for Arasan-based controllers, including FlashSS/MMCSS companion register programming, delay/DLL setup, reset/clock management, and suspend/resume.
- Important symbols/configuration: `struct st_mmc_platform_data` stores reset, interconnect clock, and optional top delay register mapping; `st_mmcss_cconfig()` programs capability/config registers for STiH407-compatible hardware based on parsed MMC caps and `f_max`; `st_mmcss_set_static_delay()`, `st_mmcss_set_dll()`, and `st_mmcss_lock_dll()` manage timing paths; `sdhci_st_set_uhs_signaling()` couples UHS mode selection with static/dynamic delay programming.
- Dependencies/integration: uses `sdhci-pltfm`, reset/clock frameworks, OF matching (`"st,sdhci"` plus compatible check for `"st,sdhci-stih407"`), and standard host add/remove/PM flows.
- Risks: capability programming is partly synthetic and pushed into sideband FlashSS registers before host registration; DLL lock is only checked above 90 MHz and uses a jiffies timeout; remove/suspend paths assume reset and both clocks can be safely toggled after core suspend.
- Study notes: unlike thin wrappers, this driver materially defines the controller’s reported capabilities via sideband config writes, so host behavior depends on both SDHCI registers and ST-specific top-level glue state.
