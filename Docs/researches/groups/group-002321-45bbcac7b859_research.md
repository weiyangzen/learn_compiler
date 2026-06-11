## `sources/bpf-next/drivers/mmc/host/rtsx_pci_sdmmc.c`
- Purpose: Realtek PCIe SD/MMC host driver implementing `mmc_host_ops` on top of the `rtsx_pci` register/DMA command engine, including SD Express handoff for newer chips.
- Important symbols/configuration: `struct realtek_pci_sdmmc` holds PCI controller state, current `mrq`, DMA cookie bookkeeping, clock/timing flags, and eject state. Core request path is `sdmmc_request()` -> workqueue `sd_request()` -> command/data helpers such as `sd_send_cmd_get_rsp()`, `sd_rw_multi()`, `sd_normal_rw()`. Tuning is handled by `sd_tuning_rx*()` and `sd_change_phase()`. Power/IOS transitions live in `sdmmc_set_ios()`, `sd_power_on/off()`, `sd_set_timing()`, `sdmmc_switch_voltage()`.
- Dependencies: Linux MMC core APIs, PCI/platform infrastructure, PM runtime, and many `rtsx_pci_*` helpers for batched register writes, DMA mapping, ping-pong/ring buffer access, and card power control.
- Integration role: Bridges MMC core requests to Realtek PCI command sequences. Probe wires into an existing `rtsx_pcr` via `platform_data`, registers card-event callback, and publishes capabilities from `pcr->extra_caps`. Removal completes unfinished transfers safely.
- Risks: Heavy controller-specific sequencing with many magic register values; correctness depends on `pcr_mutex`/`host_mutex` ordering and DMA cookie consistency. `sdmmc_request()` dereferences `mrq->data` via `sdio_extblock_cmd(mrq->cmd, data)` without guarding `data`, so safety relies on short-circuit evaluation by `sd_rw_cmd()`. SD Express mode forcibly sets `host->eject`, effectively abandoning legacy SD mode for that insertion.
- Study notes: Compare PCI and USB Realtek drivers for shared protocol patterns versus transport differences. The tuning flow chooses the midpoint of the longest passing phase window; that logic is central for UHS reliability. `init_extra_caps()` and `realtek_init_host()` are the main capability surface.

## `sources/bpf-next/drivers/mmc/host/rtsx_usb_sdmmc.c`
- Purpose: Realtek USB SD/MMC host driver using the `rtsx_usb` command transport instead of PCI DMA primitives.
- Important symbols/configuration: `struct rtsx_usb_sdmmc` tracks USB controller handle, clock/timing state, card/OCP state, and optional LED class device. Request execution is synchronous in `sdmmc_request()`, with helpers `sd_send_cmd_get_rsp()`, `sd_rw_multi()`, `sd_normal_rw()`, `sd_read_data()`, and `sd_write_data()`. Tuning uses `sd_change_phase()` and `sd_tuning_rx()`. Power state is explicit in `host->power_mode` and manipulated through `sd_set_power_mode()`.
- Dependencies: MMC core, USB core, PM runtime, `rtsx_usb_*` register/data helpers, scatterlist helpers, and optionally LED class support under `RTSX_USB_USE_LEDS_CLASS`.
- Integration role: Exposes a USB-attached card reader as an MMC host. Probe retrieves the parent `rtsx_ucr`, initializes host capabilities, optionally registers a per-host LED, and adds runtime PM hooks. Runtime PM resume forces polling and triggers card redetection.
- Risks: Card presence and over-current state are cached in `host->card_exist`/`host->ocp_stat`, so stale status can affect request rejection paths. Multi-block transfers are treated specially based on block alignment and command opcode; non-512-byte paths fall back to bounce-buffer style single-block logic. Removal completes outstanding requests but does not have the PCI worker separation, so host state races are more timing-sensitive.
- Study notes: The USB driver mirrors much of the PCI protocol logic, but uses USB bulk pipes and EP0 register access. Watch the LED work item: it runtime-resumes the device before toggling LEDs and skips changes when power is off.

## `sources/bpf-next/drivers/mmc/host/sdhci-acpi.c`
- Purpose: Generic ACPI glue for SDHCI hosts, with vendor/SoC-specific slot descriptors for Intel, Qualcomm, and AMD controllers plus DMI-based platform quirks.
- Important symbols/configuration: `struct sdhci_acpi_slot` describes per-ACPI-ID quirks, caps, PM policy, and callbacks; `struct sdhci_acpi_host` wraps the core `sdhci_host`. `sdhci_acpi_uids[]` is the main device-to-slot mapping table. Intel DSM support is encapsulated by `struct intel_host`, `intel_dsm_*()`, and `intel_start_signal_voltage_switch()`. AMD HS400 handling is customized by `amd_set_ios()`, `amd_sdhci_execute_tuning()`, `amd_sdhci_reset()`, and DLL management.
- Dependencies: SDHCI core, ACPI/DMI subsystems, MMC GPIO helpers, runtime PM, optional x86 IOSF MBI access for Bay Trail, and CQE-independent SDHCI operation.
- Integration role: Converts ACPI-described SDHCI devices into configured `sdhci_host` instances, layering in slot quirks/caps, GPIO card-detect, runtime PM, and sleep/resume handling. It is the policy layer above standard `sdhci` mechanics.
- Risks: Behavior is table-driven and split across ACPI HID/UID, DMI quirks, and vendor callbacks; missing or wrong table entries can silently misconfigure card-detect polarity, power sequencing, or supported modes. `sdhci_acpi_probe()` assumes `slot` may be absent and handles that, so capability defaults matter.
- Study notes: Intel flow is the richest path: DSM capability discovery narrows advertised UHS modes after probe. AMD path is notable because tuned-clock state survives across mode changes only through custom bookkeeping, not generic SDHCI behavior.

## `sources/bpf-next/drivers/mmc/host/sdhci-bcm-kona.c`
- Purpose: Broadcom Kona-specific SDHCI platform driver with extra top-level core reset/init and software-emulated card-detect signaling.
- Important symbols/configuration: `sdhci_bcm_kona_sd_reset()` and `sdhci_bcm_kona_sd_init()` manipulate nonstandard `KONA_SDHOST_*` registers. `sdhci_bcm_kona_sd_card_emulate()` updates CORESTAT bits to synthesize insert/remove interrupts from GPIO state. Platform ops extend standard SDHCI with `card_event` and `platform_send_init_74_clocks`.
- Dependencies: SDHCI platform layer, clock framework, OF/MMC parsing, and GPIO-based card-detect/write-protect from MMC helpers.
- Integration role: Wraps an SDHCI-compatible block that still requires Broadcom top-level enable/reset and manual card-present signaling. Probe enables the core clock, resets the host, adds the host, and optionally emulates permanent-card insertion for eMMC.
- Risks: Several timing-sensitive write-after-write delays are hard-coded because the core misbehaves on back-to-back register accesses. Card-detect depends on emulation logic matching GPIO reality; if the GPIO path is wrong, the internal SDHCI logic will not see insert/remove events.
- Study notes: This file is small but hardware-specific. The emulated CD path is the key distinction from generic `sdhci-pltfm` users.

## `sources/bpf-next/drivers/mmc/host/sdhci-brcmstb.c`
- Purpose: Broadcom STB SDHCI driver with SoC match tables, optional CQHCI integration, vendor register save/restore, custom reset behavior, and HS400 enhanced strobe support.
- Important symbols/configuration: `struct brcmstb_match_priv` defines per-compatible callbacks/flags/ops; `struct sdhci_brcmstb_priv` stores mapped config/boot regs, clock-gating state, and CQE flags. Variant-specific ops include `brcmstb_reset_74165b0()`, `sdhci_brcmstb_set_clock()`, `sdhci_brcmstb_set_uhs_signaling()`, and `sdhci_brcmstb_hs400es()`. CQE setup is routed through `sdhci_brcmstb_add_host()` and `sdhci_brcmstb_cqhci_irq()`.
- Dependencies: SDHCI platform layer, Broadcom nonstandard CFG/BOOT MMIO windows, CQHCI, clock framework, OF matching, and the helper header `sdhci-cqhci.h`.
- Integration role: Provides SoC-specific policy/errata handling around a mostly SDHCI-compatible controller. Probe selects variant behavior from OF data, maps auxiliary register blocks, adjusts capabilities from DT/clock properties, and conditionally enables CQE.
- Risks: Variant behavior is highly data-driven and mutates shared ops structures in probe (`match_priv->ops->irq = ...` when CQE is enabled), which is subtle. Suspend/resume depends on saving/restoring nonstandard config registers for some chips. Clock-base override via DT disables presets because preset values become wrong afterward.
- Study notes: Read `match_priv_*` definitions first; they are effectively the driver’s feature matrix. CQE support is additive rather than universal, and reset paths explicitly re-enable clock gating because reset clears it.

## `sources/bpf-next/drivers/mmc/host/sdhci-cadence.c`
- Purpose: Cadence SD/SDIO/eMMC host driver on top of `sdhci-pltfm`, with custom PHY programming, software tuning, enhanced-strobe control, and Pensando Elba byte-lane write handling.
- Important symbols/configuration: `struct sdhci_cdns_priv` stores HRS base, optional write-control register, reset line, PHY parameters, and enhanced-strobe state. PHY config comes from DT properties enumerated in `sdhci_cdns_phy_cfgs[]` and is applied via `sdhci_cdns_write_phy_reg()`/`sdhci_cdns_phy_init()`. Tuning is implemented in software by `sdhci_cdns_execute_tuning()` plus `sdhci_cdns_tune_blkgap()`. eMMC mode selection uses nonstandard HRS06 fields.
- Dependencies: SDHCI platform layer, OF, reset controller API, clock framework, MMC tuning helpers, and optional Elba-specific byte-enable semantics.
- Integration role: Adapts Cadence hardware, whose SDHCI slot registers live at `+0x200` and whose host/PHY controls live in separate HRS space. Probe enables v4 mode, reads/fakes capabilities, parses DT PHY tuning, and installs optional hardware-reset and enhanced-strobe callbacks.
- Risks: PHY programming and tuning depend on DT-provided values and hardware errata assumptions. The tuning algorithm picks the midpoint of the longest good streak across a limited 0..39 range; if the real valid range differs, robustness depends on those assumptions. Elba’s custom write path relies on strict locking around byte-lane control.
- Study notes: Distinguish HRS registers from the SDHCI-compatible SRS window. For SD, Cadence does not rely on standard hardware tuning; this driver reuses eMMC-like manual stepping.

## `sources/bpf-next/drivers/mmc/host/sdhci-cqhci.h`
- Purpose: Tiny shared helper for drivers that combine SDHCI and CQHCI without forcing a hard module dependency boundary.
- Important symbols/configuration: `sdhci_and_cqhci_reset()` deactivates CQE via `cqhci_deactivate()` before issuing `sdhci_reset()` when `MMC_CAP2_CQE` is enabled and `SDHCI_RESET_ALL` is requested.
- Dependencies: `cqhci.h` and `sdhci.h`.
- Integration role: Used by host drivers such as Broadcom STB and i.MX eSDHC to make full resets CQE-safe.
- Risks: Only covers full reset; command/data-only resets remain driver-specific.
- Study notes: This header exists to centralize a small but easy-to-miss reset ordering rule.

## `sources/bpf-next/drivers/mmc/host/sdhci-dove.c`
- Purpose: Minimal SDHCI platform driver for Marvell Dove with a couple of register quirks.
- Important symbols/configuration: `sdhci_dove_readw()` fakes absent `SDHCI_HOST_VERSION`/`SDHCI_SLOT_INT_STATUS` as zero; `sdhci_dove_readl()` masks out `SDHCI_CAN_VDD_300`. Quirks disable simultaneous VDD/power handling, busy IRQ, correct timeout behavior, and high-speed bit reliance.
- Dependencies: SDHCI platform layer, OF, clock framework.
- Integration role: Thin compatibility shim around a nearly standard controller. Probe just initializes the platform host, enables the clock, parses DT, and adds the host.
- Risks: Very little policy here, so correctness leans on the quirk mask being complete. The probe path does not check `devm_clk_get_enabled()` for `IS_ERR()`, so failure propagation is weaker than many newer drivers.
- Study notes: Best read as a compact example of an SDHCI shim with custom read accessors rather than deep controller logic.

## `sources/bpf-next/drivers/mmc/host/sdhci-esdhc-imx.c`
- Purpose: Large Freescale/NXP i.MX eSDHC/uSDHC driver with extensive endian/register adaptation, SoC feature flags, manual/standard tuning flows, HS200/HS400/HS400ES support, CQHCI support, and rich PM handling.
- Important symbols/configuration: `struct pltfm_imx_data` is the main per-host state: SoC feature flags, clocks, pinctrl states, saved tuning info, current DDR mode, PM QoS, and multiblock workaround state. `imx_esdhc_dt_ids[]` maps compatibles to `esdhc_soc_data` feature/quirk bitmasks. The custom SDHCI accessors (`esdhc_readl_le`, `esdhc_writew_le`, etc.) remap nonstandard register layouts and semantics. Tuning logic splits between `usdhc_execute_tuning()`, `esdhc_executing_tuning()`, auto-tuning helpers, and save/restore across suspend for power-kept SDIO. CQE support is integrated through `esdhc_cqhci_irq()` and `esdhc_cqhci_ops`.
- Dependencies: SDHCI platform layer, MMC core, MMC GPIO/pinctrl/runtime PM, Freescale eSDHC register definitions from `sdhci-esdhc.h`, CQHCI, PM QoS, and device-tree properties for platform tuning knobs.
- Integration role: This is both a compatibility layer for Freescale’s nonstandard SDHCI interpretation and a policy engine for many SoC generations. It owns clock tree management, timing mode transitions, tuning, wakeup behavior, and runtime/system suspend interactions.
- Risks: High complexity and many SoC-specific flags create broad state-space risk. Register accessor overrides are subtle and fundamental; a wrong bit mapping affects all I/O. Several workarounds are protocol- and card-type-specific, e.g. SDIO multiblock behavior, ACMD23 limitations, saved tuning for keep-power SDIO, and HS400 strobe DLL sequencing.
- Study notes: Read in layers: `esdhc_soc_data` flags -> custom SDHCI accessors -> clock/timing/tuning -> PM/CQE. The driver’s behavior is dominated by feature flags such as `ESDHC_FLAG_USDHC`, `*_MAN_TUNING`, `*_STD_TUNING`, `*_HS400*`, and `*_STATE_LOST_IN_LPMODE`.

## `sources/bpf-next/drivers/mmc/host/sdhci-esdhc-mcf.c`
- Purpose: ColdFire-family Freescale eSDHC driver for big-endian hardware with custom clock divider logic, endian-swapped data handling, and platform-data-based card/bus configuration.
- Important symbols/configuration: `struct pltfm_mcf_data` stores three clocks plus bus-width/shadow state. Big-endian accessors (`esdhc_mcf_read*/write*`) reinterpret SDHCI register layout and preserve host-control semantics. `esdhc_mcf_pltfm_set_clock()` derives divisors from ColdFire PLL registers and programs SDCLKFS/DVS manually. DMA read data is byte-swapped post-transfer in `esdhc_mcf_request_done()`, and write bounce buffers are pre-swapped in `esdhc_mcf_copy_to_bounce_buffer()`.
- Dependencies: SDHCI platform layer, generic Freescale eSDHC register definitions, platform data `struct mcf_esdhc_platform_data`, and clock framework.
- Integration role: Adapts an eSDHC-derived but big-endian ColdFire controller to the generic SDHCI stack, with required software data-endian correction and mandatory platform-data configuration.
- Risks: Depends on external platform data rather than DT/ACPI, so misconfigured `cd_type`/`max_bus_width` will directly misstate host behavior. The data-path byte swapping is essential for DMA correctness; missing it would corrupt transfers silently.
- Study notes: The big-endian accessor layer and bounce-buffer/data-swap path are the main items to understand. This driver intentionally disables CMD23 via quirk because the controller times out on large cards otherwise.

## `sources/bpf-next/drivers/mmc/host/sdhci-esdhc.h`
- Purpose: Shared Freescale/NXP eSDHC register/quirk definitions used by both OF/platform drivers.
- Important symbols/configuration: `ESDHC_DEFAULT_QUIRKS` is the baseline SDHCI quirk bundle. The header defines nonstandard register offsets and bitfields such as `ESDHC_PRSSTAT`, `ESDHC_SYSTEM_CONTROL`, tuning block registers, DLL config/status registers, and DMA system control bits.
- Dependencies: Assumes inclusion from eSDHC-family drivers alongside SDHCI definitions.
- Integration role: Common ABI/header contract for eSDHC-specific register programming in `sdhci-esdhc-imx.c` and `sdhci-esdhc-mcf.c`.
- Risks: Many downstream behaviors depend on these constants matching silicon documentation exactly; wrong masks here would corrupt all users.
- Study notes: Useful as a glossary while reading the i.MX and ColdFire drivers; it contains no logic, only shared hardware vocabulary.

## `sources/bpf-next/drivers/mmc/host/sdhci-iproc.c`
- Purpose: Broadcom iProc/Arasan SDHCI platform driver supporting several SoC variants, including 32-bit-register-only integrations with write-shadow workarounds and missing-capability overrides.
- Important symbols/configuration: `struct sdhci_iproc_data` supplies per-variant `sdhci_pltfm_data`, synthetic caps/caps1, extra MMC caps, and whether hardware capability registers are incomplete. `struct sdhci_iproc_host` stores shadow copies for `BLOCK_SIZE/BLOCK_COUNT` and `TRANSFER_MODE/COMMAND` to avoid the Arasan back-to-back write bug. Variant tables include `iproc_cygnus_data`, `bcm2835_data`, `bcm2711_data`, and `bcm7211a0_data`.
- Dependencies: SDHCI platform layer, OF/ACPI match tables, optional clock framework, and MMC OF parsing.
- Integration role: Selects variant quirks/ops from firmware match data, optionally injects synthetic capabilities, and provides 32-bit accessor shims where the integration cannot safely perform narrow writes.
- Risks: Shadow-register correctness is critical; commands rely on delayed emission of block and transfer state. Some variants intentionally ignore hardware caps and substitute hard-coded values, so maintenance must keep tables aligned with real silicon behavior. BCM2711 minimum clock is artificially raised to avoid hangs when the core/bus clock gap is too large.
- Study notes: Separate the transport quirk (`sdhci_iproc_32only_ops`) from the variant policy tables. The most distinctive logic is the command/block shadowing workaround for successive writes to the same 32-bit word.
