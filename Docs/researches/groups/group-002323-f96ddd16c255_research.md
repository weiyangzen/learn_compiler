## `sources/bpf-next/drivers/mmc/host/sdhci-of-dwcmshc.c`
Purpose: platform SDHCI driver for Synopsys DesignWare Mobile Storage Host Controller, with a large amount of SoC-specific glue for Rockchip, T-Head, Sophgo, Eswin, Canaan, HPE, BlueField-3, and generic DWCMSHC variants.

Important symbols/configuration:
- `struct dwcmshc_priv` carries shared controller state: core/bus/aux clocks, vendor area offsets, SoC-private data, PHY delay line, and flags like `FLAG_IO_FIXED_1V8`.
- `struct dwcmshc_pltfm_data` and SoC wrappers (`rockchip_pltfm_data`, `k230_pltfm_data`) define per-compatible `sdhci_ops`, init hooks, post-init hooks, and optional CQHCI ops.
- Many register/mask definitions map vendor areas, PHY/DLL blocks, and SoC-specific knobs; `to_pltfm_data()` is central for downcasting shared private state to SoC-specific pdata.
- Shared quirks include 128MB ADMA boundary splitting (`dwcmshc_adma_write_desc`, `dwcmshc_set_tran_desc`), CMD reset interrupt cleanup (`dwcmshc_reset`), auto-CMD23 gating (`dwcmshc_check_auto_cmd23`), and CQE wiring (`dwcmshc_cqhci_init`).
- Matching is driven by `sdhci_dwcmshc_dt_ids[]` and optional ACPI IDs; per-compatible pdata selects clocks, resets, PHY tuning, CQE, HS400, and PM behavior.

Dependencies/integration:
- Built on `sdhci-pltfm`, `sdhci-cqhci`, and `cqhci`; integrates with MMC core via `mmc_host_ops` overrides for request, tuning, HS400 enhanced strobe, and voltage switching.
- Relies heavily on common kernel clock/reset/regmap/PM-runtime APIs and DT/ACPI properties (`supports-cqe`, `rockchip,txclk-tapnum`, `eswin,hsp-sp-csr`, `hpe,gxp-sysreg`, etc.).
- Probe flow: `sdhci_pltfm_init()` -> optional clocks -> `mmc_of_parse()` -> SoC `init()` -> optional v4 mode/CQE -> `sdhci_setup_host()` -> `__sdhci_add_host()`.

Risks:
- This file is register-order sensitive; many paths assume exact reset/clock/PHY sequencing and can fail subtly if reordered.
- Several SoC tuning routines are ad hoc search algorithms (`cv18xx`, `eic7700`, `th1520`, `rk35xx`) with hardcoded bounds/timeouts; regressions are likely if shared helpers are “simplified”.
- CQE and runtime PM interact with controller-specific reset/clock quirks; missed interrupt clearing or clock gating can leave hardware wedged.
- Some code paths branch on `caps2` to infer SD vs eMMC; capability setup bugs would misconfigure PHY or signaling.

Study notes:
- Read by layers: common helpers first, then one SoC family at a time, then pdata tables, then probe/remove/PM.
- Rockchip paths are the densest: clock programming, DLL setup, CQE differences, and revision-specific HS400 behavior.
- The pdata tables near the bottom are the best map from DT compatible to actual behavior.

## `sources/bpf-next/drivers/mmc/host/sdhci-of-esdhc.c`
Purpose: OF driver for Freescale/NXP eSDHC controllers that are SDHCI-like but register-incompatible, with extensive fixups for endian, bit layout, timing/tuning errata, and SoC-specific clock limits.

Important symbols/configuration:
- `struct sdhci_esdhc` stores vendor/spec versions, quirk flags, effective peripheral clock, clock-fixup table, and divider ratio.
- The core abstraction is the read/write fixup layer: `esdhc_readl/w/b_fixup()` and `esdhc_writel/w/b_fixup()` translate between SDHCI expectations and eSDHC register layout/semantics.
- Endian-specific ops tables (`sdhci_esdhc_be_ops`, `sdhci_esdhc_le_ops`) swap accessors but share the same higher-level behavior.
- `esdhc_of_set_clock()` is a major control point: applies SoC clock caps, computes pre-divider/divider, handles HS400 DLL/tuning block setup, and records `div_ratio`.
- Tuning support includes hardware tuning, erratum detection, and a software tuning fallback (`esdhc_prepare_sw_tuning`, `esdhc_execute_sw_tuning`, `esdhc_execute_tuning`).

Dependencies/integration:
- Uses `sdhci-pltfm`, `sdhci-esdhc.h`, MMC core, `soc_device_match()`, OF compatible data, DMA mask setup, and optional SCFG syscon access for voltage switching.
- Probe wires `mmc_host_ops` for voltage switch, tuning, and HS400 preparation, then applies SoC/vendor quirks before `sdhci_add_host()`.

Risks:
- The register fixup layer is the entire correctness boundary; small bitfield mistakes corrupt standard SDHCI behavior globally.
- Tuning logic depends on SoC family errata tables and on `div_ratio`; bad clock programming can invalidate tuning assumptions.
- Several behaviors depend on vendor version thresholds (`VENDOR_V_22`, `VENDOR_V_23`); misdetected host version changes DMA, reset, clock, and timeout behavior.
- Suspend/resume restores only selected state and forces retune for non-mode-3 tuning; PM regressions are plausible.

Study notes:
- Understand this file as “SDHCI compatibility shims + SoC errata”.
- Start with the read/write fixups, then clocking, reset, voltage switching, and tuning.
- The `esdhc_clk_fixup` tables and `soc_device_attribute` arrays are the compact source of platform-specific policy.

## `sources/bpf-next/drivers/mmc/host/sdhci-of-hlwd.c`
Purpose: tiny OF driver for the Nintendo Wii “Hollywood” SDHCI controller.

Important symbols/configuration:
- The only real quirk is write pacing: `sdhci_hlwd_writel/writew/writeb()` call the big-endian byte-swapped helpers and then delay `5us`.
- `sdhci_hlwd_ops` uses `sdhci_be32bs_*` accessors and otherwise standard SDHCI operations.
- `sdhci_hlwd_pdata` sets DMA-address/size quirks for 32-bit hardware.

Dependencies/integration:
- Very thin wrapper over `sdhci-pltfm`; probe is just `sdhci_pltfm_init_and_add_host()`.
- DT binding is a single compatible: `"nintendo,hollywood-sdhci"`.

Risks:
- The mandatory post-write delay is the hardware workaround; removing or reducing it likely causes unstable register programming.
- There is no device-specific reset/tuning/PM logic beyond generic platform PM ops.

Study notes:
- This file is mostly valuable as an example of a minimal SDHCI platform driver with endian/write-timing quirks.
- The hardware contract is explicit: “delay after every write or things go horribly wrong.”

## `sources/bpf-next/drivers/mmc/host/sdhci-of-k1.c`
Purpose: SDHCI platform driver for SpacemiT K1/K3 controllers, with custom PHY/DLL handling and HS200/HS400 eMMC support.

Important symbols/configuration:
- Registers are concentrated in a small vendor block: MMC control, TX config, PHY control/function, DLL config/status, and pad config.
- `struct spacemit_sdhci_host` stores enabled `core` and `io` clocks; `pltfm_host->clk` is set to the IO clock.
- Helper bitops (`spacemit_sdhci_setbits/clrbits/clrsetbits`) keep vendor-register updates readable and preserve unrelated bits.
- `spacemit_sdhci_reset()` re-enables PHY and pad settings after full reset and marks MMC-card mode when MMC is present.
- HS400 support is split across `spacemit_sdhci_pre_select_hs400`, `spacemit_sdhci_post_select_hs400`, `spacemit_sdhci_pre_hs400_to_hs200`, and `spacemit_sdhci_hs400_enhanced_strobe`, all backed by `spacemit_sdhci_phy_dll_init()`.

Dependencies/integration:
- Uses common SDHCI platform code plus clock/reset frameworks and `mmc_of_parse()`.
- Probe conditionally installs MMC host callbacks only when MMC support is present (`!MMC_CAP2_NO_MMC`), then fetches clocks/resets and adds the host.

Risks:
- The DLL lock polling timeout is only 100us; marginal silicon or clock instability will warn and possibly run degraded.
- `set_uhs_signaling()` only sets HS200/HS400 bits and does not explicitly clear old mode bits; correctness depends on reset/downgrade paths.
- Probe error handling is minimal; the platform init path assumes `sdhci_pltfm_init()` failures are the main early-stop cases.

Study notes:
- The key design is “generic SDHCI core + vendor sideband state machine”.
- Read reset, UHS signaling, and HS400 transition helpers together; they form a coherent PHY mode sequence.

## `sources/bpf-next/drivers/mmc/host/sdhci-of-ma35d1.c`
Purpose: Nuvoton MA35D1 SDHCI platform driver with command-conflict control, 128MB ADMA boundary handling, pinctrl-based voltage switching, and reset-before-tuning restore logic.

Important symbols/configuration:
- `struct ma35_priv` holds reset control and optional pinctrl states for default vs UHS signaling.
- `restore_data[]` enumerates SDHCI/vendor registers that must survive the reset required before tuning.
- `ma35_adma_write_desc()` mirrors the common 128MB-split workaround used by other drivers.
- `ma35_set_clock()` toggles `MA35_SDHCI_CMD_CONFLICT_CHK` based on whether clock exceeds `MMC_HIGH_52_MAX_DTR`.
- `ma35_execute_tuning()` snapshots selected registers, hard-resets the block, restores the snapshot, then delegates to generic `sdhci_execute_tuning()`.

Dependencies/integration:
- Uses `sdhci-pltfm`, clock/reset/pinctrl/regmap APIs, and optional `"nuvoton,sys"` syscon phandle to assert voltage stability for 1.8V.
- Probe sets host callbacks for voltage switching and tuning, then configures DMA burst chunking in `MA35_SDHCI_MBIUCTL` after `sdhci_add_host()`.

Risks:
- Tuning restore depends entirely on `restore_data[]`; omitted state would be silently lost across the forced reset.
- Pinctrl transitions are optional and error-tolerant, so board pin states must be correct in DT or voltage switching may only be partially implemented.
- Post-add-host MBIU programming means runtime behavior changes after registration; failures before that point leave the host in a different state.

Study notes:
- This file is straightforward: one shared platform driver with three nonstandard behaviors: conflict-check switching, ADMA split, and reset-backed tuning.
- The explicit register-restore table is the most important implementation detail.

## `sources/bpf-next/drivers/mmc/host/sdhci-of-sparx5.c`
Purpose: Microchip Sparx5 SDHCI OF driver for a DW-based controller, adding syscon-controlled clock delay/cacheability tuning and eMMC-specific sideband control.

Important symbols/configuration:
- `struct sdhci_sparx5_data` stores the host pointer, CPU syscon regmap, and configured clock delay.
- CPU syscon registers control `MSHC_DLY_CC` delay and ACP cache attributes; host-side vendor register `MSHC2_EMMC_CTRL` controls eMMC reset and eMMC-mode tagging.
- `sdhci_sparx5_adma_write_desc()` implements the same 128MB boundary split workaround seen in other DWC-based drivers.
- `sdhci_sparx5_set_emmc()` and `sdhci_sparx5_reset_emmc()` keep `CARD_IS_EMMC` and RST_N behavior correct for non-removable media.
- Pdata forces `SDHCI_QUIRK2_HOST_NO_CMD23` and `SDHCI_QUIRK2_NO_1_8_V`.

Dependencies/integration:
- Uses `sdhci-pltfm`, clock framework, OF parsing, `syscon_regmap_lookup_by_compatible()`, and optional DT property `microchip,clock-delay`.
- Probe sets delay through syscon, performs eMMC hardware reset for non-removable cards, suppresses SD/SDIO caps for eMMC, then registers the host.

Risks:
- `delay_clock` defaults are weakly initialized; only valid DT values are applied, otherwise behavior depends on zeroed allocation state.
- Cacheability handling is conditional on DMA mode and `CONFIG_DMA_DECLARE_COHERENT`; DMA behavior may differ noticeably across builds.
- Non-removable detection gates eMMC-specific behavior, so incorrect removable metadata would misconfigure reset and capability masking.

Study notes:
- This is a good example of a small glue layer around a DWC/SDHCI core.
- The meaningful logic is mostly outside SDHCI registers, in system-controller sideband configuration.

## `sources/bpf-next/drivers/mmc/host/sdhci-omap.c`
Purpose: full-featured TI OMAP/AM/DRA SDHCI driver with OMAP-specific register block handling, voltage/PBIAS management, runtime PM context save/restore, iodelay pinctrl switching, and a custom DLL-based tuning algorithm.

Important symbols/configuration:
- `struct sdhci_omap_host` is large and stateful: regulator/pbias state, pinctrl states, wake IRQ, tuning state, SoC-specific register offset, and saved context (`con/hctl/sysctl/capa/ie/ise`).
- `struct sdhci_omap_data` provides per-compatible base offsets and flags like `SDHCI_OMAP_REQUIRE_IODELAY` and `SDHCI_OMAP_SPECIAL_RESET`.
- OMAP-specific accessors operate on the sideband register window, distinct from the SDHCI window adjusted by `host->ioaddr += offset`.
- Core customizations include voltage switching with PBIAS/VQMMC (`sdhci_omap_start_signal_voltage_switch`), custom clock/divisor programming, optional external DMA slave mode, special reset semantics, and busy/card-detect helpers.
- Tuning is highly custom: `sdhci_omap_execute_tuning()` scans DLL phase windows, incorporates CPU thermal zone temperature, avoids DCRC erratum issues, and works around single-point failures.

Dependencies/integration:
- Heavy integration with MMC core, regulators, pinctrl, runtime PM, thermal framework, OF IRQs, SoC matching, and wake IRQ handling.
- Probe sequence is substantial: parse DT, set fclk rate, enable runtime PM, patch capabilities from regulators, install `mmc_host_ops`, optionally switch to external DMA, configure iodelay pinctrl states, then `__sdhci_add_host()`.

Risks:
- This driver is sequencing-sensitive across power, voltage, clock, and pinctrl; PM or tuning changes can easily break only some SoCs/modes.
- Runtime suspend/resume relies on partial context save/restore plus PM-domain callbacks outside this file; debugging failures requires understanding both layers.
- Tuning behavior depends on thermal zone availability; missing `cpu_thermal` causes tuning failure for high-speed modes.
- The special reset path intentionally suppresses data reset during tuning; generic cleanup assumptions do not apply.

Study notes:
- Best read in four passes: register model/offsets, power-voltage-clock path, tuning path, then PM/context handling.
- `sdhci_omap_set_ios()` is the integration pivot tying bus mode, iodelay pinctrl, and generic SDHCI ios changes together.

## `sources/bpf-next/drivers/mmc/host/sdhci-pci-arasan.c`
Purpose: PCI fixup module for an Arasan SD/MMC controller with an integrated PHY, layered onto the generic `sdhci-pci` infrastructure.

Important symbols/configuration:
- Extra host registers `PHY_ADDR_REG`/`PHY_DAT_REG` expose a sideband PHY access protocol using `PHY_WRITE` and `PHY_BUSY`.
- `struct arasan_host` only caches the last changed clock (`chg_clk`) to avoid redundant PHY reprogramming.
- `arasan_phy_init()` calibrates pads and enables CMD/DATA/STRB/CLOCK paths; `arasan_phy_set()` switches PHY mode, tap delays, drive type, DLL trim, and clock frequency selection.
- `arasan_select_phy_clock()` maps MMC timing/clock/enhanced-strobe state to specific PHY settings.
- The exported `sdhci_arasan` fixup object supplies `probe_slot`, custom ops, and private storage for the PCI core to consume.

Dependencies/integration:
- Depends entirely on `sdhci-pci` and generic `sdhci` infrastructure; no standalone probe/driver here.
- The custom `set_clock` first lets SDHCI program the clock, then updates PHY mode/taps to match the new bus mode.

Risks:
- PHY sideband access uses very short polling timeouts; slow PHY responses fail the entire init/reprogram path.
- `arasan_select_phy_clock()` uses `host->mmc_host_ops.hs400_enhanced_strobe` presence as part of mode selection, which is unusual and easy to misunderstand.
- Many return values from `arasan_phy_set()` are ignored by the caller `arasan_select_phy_clock()`.

Study notes:
- Treat this as a PHY companion to the PCI core, not a full host driver.
- The important artifact is the mode table encoded in `arasan_select_phy_clock()`.

## `sources/bpf-next/drivers/mmc/host/sdhci-pci-core.c`
Purpose: generic PCI-bus SDHCI driver plus a very large quirk/fixup matrix for vendor-specific controllers, power management, CQHCI variants, GPIO card-detect overrides, and per-device probe hooks.

Important symbols/configuration:
- Core objects are `struct sdhci_pci_chip` and `struct sdhci_pci_slot` (from included headers); this file manages chip-wide probe/remove/PM and per-slot host allocation/registration.
- The `struct sdhci_pci_fixes` mechanism drives almost everything vendor-specific: extra quirks, custom ops, private data size, probe hooks, add/remove host hooks, PM hooks, and DMI/GPIO CD overrides.
- There are many vendor families encoded inline: Ricoh, ENE, Marvell/Cafe, Intel (BYT/GLK/Merrifield/etc.), JMicron, SysKonnect, VIA, Realtek, AMD, plus external fixups like Arasan/O2/Synopsys/Genesys.
- CQHCI support is integrated for selected Intel eMMC variants via `sdhci_cqhci_irq`, `glk_cqhci_ops`, `glk_emmc_add_host`, and PM wrappers.
- The PCI device table `pci_ids[]` is effectively the driver’s hardware policy database.

Dependencies/integration:
- Builds on `sdhci`, `sdhci-pci`, `sdhci-cqhci`, `sdhci-uhs2`, MMC core, PCI runtime/system PM, ACPI DSM, DMI, GPIO lookup tables, and optional x86 IOSF-MBI.
- Generic probe flow: enable PCI device -> build `sdhci_pci_chip` from `pci_ids` fixups -> run chip probe hook -> probe each slot with `sdhci_alloc_host()` and mapped BAR -> apply slot hooks -> `sdhci_add_host()` or fixup add_host -> optionally enable runtime PM.

Risks:
- The file mixes framework code with large amounts of device-specific policy; local cleanups can accidentally break a narrow vendor quirk path.
- Intel code is especially stateful: ACPI DSMs, LTR PM QoS exposure, CQHCI, runtime retune workarounds, and power-control recovery.
- Slot probing assumes PCI slot-info semantics and BAR layout; any malformed device or quirked `num_slots` change can cascade into bad mapping/probing.
- PM error handling is mostly rollback loops; partial failures can leave already-resumed or already-suspended slots in mixed states.

Study notes:
- Read in layers: generic PM helpers, generic probe/remove path, then vendor quirk blocks one family at a time.
- The `sdhci_pci_fixes` struct and `pci_ids[]` mapping are the organizing backbone; understanding those makes the rest of the file navigable.
- For Intel paths, follow the chain from `probe_slot` to custom ops to PM hooks to debugfs/LTR helpers; the logic is spread across many helpers.
