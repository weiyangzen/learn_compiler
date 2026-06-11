## `sources/bpf-next/drivers/ata/ahci.c`
- Purpose: PCI AHCI low-level driver for libata. It binds large vendor/device ID tables to per-board capability profiles, applies chipset/system quirks, sets up PCI/MMIO/interrupts/DMA, and activates the generic AHCI engine via libahci/libata helpers.
- Important symbols/config: `ahci_port_info[]` is the main quirk matrix, mapping `board_ids` to `AHCI_HFLAG_*`, ATA flags, and custom `ata_port_operations`. `ahci_pci_tbl[]` is the binding surface. `ahci_pci_driver` wires `probe/remove/shutdown` plus PM. Module params `marvell_enable`, `mobile_lpm_policy`, `mask_port_map`, and `mask_port_ext` are externally visible runtime configuration knobs.
- Dependencies/integration: depends on `ahci.h` types/constants, `ahci_ops`/`ahci_pmp_retry_srst_ops`, libata reset helpers, PCI core, DMI, PM, and optional AHCI remap support (`linux/ahci-remap.h`). `ahci_init_one()` is the integration hub: enable PCI, map BAR, save/patch capabilities, allocate `ata_host`, configure IRQs and DMA masks, then call `ahci_host_activate()`.
- Risks/quirks: heavy reliance on DMI and PCI-ID-specific behavior means regressions are easy when touching flags or tables. Special reset paths (`ahci_vt8251_hardreset`, `ahci_p5wdh_hardreset`, `ahci_avn_hardreset`) encode controller-specific recovery logic. Port-mask parsing from strings is permissive but easy to misconfigure. Intel PCS, Apple MCP89, SB600 DMA width, LPM/suspend quirks, and remapped NVMe detection all change host behavior materially.
- Study notes: follow the probe path in order: device match -> `ahci_pci_save_initial_config()` -> capability-derived `pi.flags` -> host/port initialization -> PM hooks. The most important mental model is that this file is mostly policy/quirk glue around generic AHCI operations defined elsewhere.

## `sources/bpf-next/drivers/ata/ahci.h`
- Purpose: shared AHCI register definitions, bitfields, DMA layout constants, private data structures, inline helpers, and exported libahci function declarations used by both PCI and platform drivers.
- Important symbols/config: register offsets like `HOST_*`, `PORT_*`, DMA sizing constants such as `AHCI_MAX_CMDS`, `AHCI_CMD_TBL_SZ`, and quirk flags `AHCI_HFLAG_*`. `struct ahci_host_priv` is the key cross-driver state object; `struct ahci_port_priv` stores per-port DMA/FIS/FBS/LED state.
- Dependencies/integration: includes PCI, clock, PHY, regulator, and libata headers because platform drivers populate optional resources directly into `ahci_host_priv`. `AHCI_SHT()` standardizes SCSI host templates across drivers.
- Risks/quirks: structure fields like `start_engine`, `stop_engine`, `irq_handler`, `phys[]`, and port masks are mutation points used by many glue drivers; changes ripple widely. `mask_port_map` semantics are subtle: zero means “all available,” not “no ports.”
- Study notes: this header defines the contract between generic AHCI code and all glue drivers. Understanding `ahci_host_priv` plus `AHCI_HFLAG_*` is prerequisite for reading the rest of the directory.

## `sources/bpf-next/drivers/ata/ahci_brcm.c`
- Purpose: Broadcom SATA3 platform glue driver that configures top-level controller registers, PHY power/reset sequences, endianness, ALPM tuning, and a custom recovery path around the generic platform AHCI host.
- Important symbols/config: `struct brcm_ahci_priv` stores `top_ctrl`, `port_mask`, reset handles, version, and quirks. `ahci_of_match[]` maps DT compatibles to `enum brcm_ahci_version`. `BRCM_AHCI_QUIRK_SKIP_PHY_ENABLE` alters PHY handling for some versions.
- Dependencies/integration: builds on `ahci_platform_get_resources()`, `ahci_platform_enable_*()`, `ahci_platform_init_host()`, and standard `ahci_ops`. Uses reset control, DT resources by name (`top-ctrl`), and optional PHY objects already stored in `hpriv`.
- Risks/quirks: `brcm_ahci_read_id()` does intrusive recovery after IDENTIFY failure by disabling interrupts, power-cycling SATA clocks, resetting PHYs, and reinitializing all PHYs. Version handling changes NCQ and engine behavior. Suspend/resume duplicates parts of generic resume to avoid resource refcount skew.
- Study notes: focus on `brcm_ahci_probe()`, then `brcm_sata_init()`, `brcm_sata_phys_enable()`, and `brcm_sata_alpm_init()`. The driver is a good example of a platform wrapper that mostly delegates host lifecycle to `ahci_platform_*`.

## `sources/bpf-next/drivers/ata/ahci_ceva.c`
- Purpose: CEVA/Xilinx platform glue that programs vendor-specific AHCI/PHY/AXI timing registers from device-tree parameters before bringing up a generic AHCI host.
- Important symbols/config: CEVA register block at `AHCI_VEND_*`; `struct ceva_ahci_priv` caches per-port timing words (`pp2c`..`pp5c`), AXI cache config, and a broken-Gen2 flag. Module param `rx_watermark` affects receive watermark programming.
- Dependencies/integration: uses `ahci_platform_get_resources()`, custom `ceva_ahci_platform_enable_resources()` for reset/PHY sequencing, then `ahci_ceva_setup()` before `ahci_platform_init_host()`. DT properties `ceva,p*-*` are mandatory inputs.
- Risks/quirks: probe fails hard if timing properties are missing. `ceva_ahci_read_id()` masks DEVSLP support out of IDENTIFY data because hardware lacks device sleep. Resume re-enables resources and reprograms vendor registers before host resume.
- Study notes: the driver is configuration-heavy rather than policy-heavy. Read `ahci_ceva_setup()` to see exactly which vendor registers are tied to which DT properties.

## `sources/bpf-next/drivers/ata/ahci_da850.c`
- Purpose: TI DaVinci DA850 platform glue with PHY setup, REFCLK-derived multiplier calculation, and reset workarounds for direct-attached disks and unstable hard reset.
- Important symbols/config: `ahci_da850_calculate_mpy()` converts the external reference clock to PHY `MPY` encoding. `da850_sata_init()` writes the PHY control register. Custom reset ops are `ahci_da850_softreset()` and `ahci_da850_hardreset()`.
- Dependencies/integration: reuses `ahci_platform_ops` with reset overrides. Requires two clocks (`fck`, `refclk`) and a second MMIO resource for a powerdown register. Generic host activation is still done by `ahci_platform_init_host()`.
- Risks/quirks: hard reset may require up to `HARDRESET_RETRIES` due to SoC clocking instability; PMP-enabled softreset can break direct-attached disks and falls back to `pmp=0`. MPY calculation assumes specific refclk divisibility and a fixed 1.5 GHz PLL target.
- Study notes: the core of the file is not AHCI logic but board-specific PHY math and libata reset policy overrides.

## `sources/bpf-next/drivers/ata/ahci_dm816.c`
- Purpose: TI DM816 platform glue that initializes the SATA PHY from reference clock data and applies a PMP-related softreset workaround.
- Important symbols/config: `pll_mpy_table[]` plus `ahci_dm816_get_mpy_bits()` derive PHY multiplier encoding. `ahci_dm816_phy_init()` programs two PHY control registers, enabling PLL only on port 0. `ahci_dm816_softreset()` retries with `pmp=0` on direct-attach failure.
- Dependencies/integration: uses generic `ahci_platform_get_resources()`, `ahci_platform_enable_resources()`, and `ahci_platform_init_host()`. Depends on platform-provided clocks already stored into `hpriv`.
- Risks/quirks: assumes two clocks and refclk divisibility by 100; otherwise probe fails. Only softreset is customized, so platform correctness hinges on PHY programming succeeding.
- Study notes: this file is a smaller sibling of `ahci_da850.c`; compare both to see how TI reused the same PMP workaround with different PHY encodings.

## `sources/bpf-next/drivers/ata/ahci_dwc.c`
- Purpose: Synopsys DesignWare AHCI platform driver that adds capability validation, timer setup, per-port DMA transaction-size programming from DT, and structured platform hooks around the generic AHCI platform layer.
- Important symbols/config: DWC-specific host/port registers (`AHCI_DWC_HOST_*`, `AHCI_DWC_PORT_DMACR`). `struct ahci_dwc_plat_data` carries platform hooks/flags; `struct ahci_dwc_host_priv` persists programmed timer and `DMACR` values for resume.
- Dependencies/integration: uses `ahci_platform_get_resources()` via `ahci_dwc_get_resources()`, then `ahci_platform_enable_resources()` and `ahci_platform_init_host()`. Reads child DT nodes for per-port `snps,tx-ts-max` / `snps,rx-ts-max`.
- Risks/quirks: `ahci_dwc_check_cap()` mutates saved capabilities/port capability bits if hardware parameters say MPS/CPD/FBS are unsupported; this is subtle and affects later generic initialization. Resume depends on replaying saved `timv` and `dmacr[]` values correctly.
- Study notes: this driver is notable for separating “init once” and “reinit on resume” state, rather than recomputing from hardware. `ahci_dwc_init_dmacr()` is the main DT-to-register bridge.

## `sources/bpf-next/drivers/ata/ahci_imx.c`
- Purpose: Freescale/NXP i.MX AHCI glue driver covering multiple SoC generations, including PHY CR-bus access, custom SATA power/clock/reset sequencing, i.MX53 temperature monitoring, and i.MX8QM multi-PHY bring-up.
- Important symbols/config: `enum ahci_imx_type` selects behavior. `struct imx_ahci_priv` stores clocks, regmap, PHY handles, hotplug/no-device state, and parsed PHY tuning. `ahci_imx_hotplug` module parameter changes the no-device power-down policy.
- Dependencies/integration: depends on syscon/regmap for `IOMUXC_GPR*`, generic `ahci_platform_*`, generic PHY API, hwmon/thermal for i.MX53, and DT/`device_get_match_data()` for SoC selection. Uses custom port ops with overridden `error_handler` and `softreset`.
- Risks/quirks: `ahci_imx_error_handler()` permanently powers down the link on first no-device detection unless hotplug is enabled, which is a significant behavioral change. PHY programming paths differ sharply across IMX53/6Q/6QP/8QM. DT PHY tuning properties are translated through lookup tables and invalid values silently fall back to defaults with logging.
- Study notes: read the file in layers: low-level PHY CR access helpers, temperature-monitor path, power/enable path (`imx_sata_enable()` / `imx_sata_disable()`), then probe. This is one of the most feature-dense glue drivers in the set.

## `sources/bpf-next/drivers/ata/ahci_mtk.c`
- Purpose: minimal MediaTek platform glue that toggles a PHY-mode syscon bit, sequences three reset lines, and then hands off to the generic AHCI platform driver.
- Important symbols/config: `struct mtk_ahci_plat` stores optional `regmap` plus `axi/sw/reg` resets. `mediatek,phy-mode` DT property activates syscon-based SATA mode selection.
- Dependencies/integration: uses `syscon_regmap_lookup_by_phandle()`, reset control, and `ahci_platform_*` helpers. Port behavior is pure `ahci_platform_ops`.
- Risks/quirks: reset sequence is strict and stateful; failures midway can leave hardware partially reset. Driver assumes enabling SATA mode through `SYS_CFG` is sufficient when the DT property exists.
- Study notes: this is a straightforward example of a thin platform wrapper; most logic is resource preparation, not transport behavior.

## `sources/bpf-next/drivers/ata/ahci_mvebu.c`
- Purpose: Marvell EBU SoC glue that configures MBUS windows/vendor registers and works around a PxFBS reset erratum by overriding engine stop behavior.
- Important symbols/config: `struct ahci_mvebu_plat_data` selects `plat_config` and optional `AHCI_HFLAG_SUSPEND_PHYS`. `ahci_mvebu_armada_380_config()` sets DRAM windows and “regret” mode; `ahci_mvebu_armada_3700_config()` toggles a vendor bit. `ahci_mvebu_stop_engine()` preserves `PORT_FBS`.
- Dependencies/integration: uses `mv_mbus_dram_info()`, `ahci_platform_*`, and the generic platform port ops except for `hpriv->stop_engine`. OF match chooses per-SoC platform data.
- Risks/quirks: the stop-engine override is critical for PMP/FBS hot-swap erratum handling; breaking it risks silent PMP issues. Armada 380 probe can fail if MBUS DRAM info is unavailable.
- Study notes: this file is valuable for seeing how `ahci_host_priv` callback overrides are used to patch generic engine control without forking the rest of the stack.

## `sources/bpf-next/drivers/ata/ahci_octeon.c`
- Purpose: very small Cavium Octeon III glue layer that programs endianness/read-command bits in a shim register and then populates a child AHCI platform device from DT.
- Important symbols/config: `CVMX_SATA_UCTL_SHIM_CFG` plus endian/read-command fields are the only hardware-specific programming here.
- Dependencies/integration: depends on Octeon CSR accessors (`cvmx_readq_csr`, `cvmx_writeq_csr`) and `of_platform_populate()` rather than directly instantiating an AHCI host. This driver is effectively a pre-init wrapper around a subordinate platform device.
- Risks/quirks: if there is no device node, nothing gets instantiated. Correct endianness is compile-time dependent on `__BIG_ENDIAN`; mistakes here would corrupt CSR/DMA interpretation.
- Study notes: unlike other files, this one does not call `ahci_platform_init_host()` itself; it exists to prepare hardware and spawn the generic child node.

## `sources/bpf-next/drivers/ata/ahci_platform.c`
- Purpose: generic non-PCI AHCI platform driver that acquires standard resources, applies a small number of compatibility quirks, and activates the common AHCI platform port operations.
- Important symbols/config: two static `ata_port_info` variants, one with `ATA_FLAG_NO_LPM` for specific ACPI IDs. `ahci_probe()` is intentionally short: get resources, enable them, apply Hisilicon flags, choose port info from match data, initialize host.
- Dependencies/integration: central dependency for many glue drivers through `ahci_platform_*` APIs, but this file itself is also a concrete driver for `generic-ahci` and compatible nodes/ACPI class devices.
- Risks/quirks: only a narrow set of platform quirks are handled here; everything else must be done by dedicated glue drivers. `device_get_match_data()` on ACPI can change port policy without obvious local code.
- Study notes: this is the clean baseline implementation; compare other platform drivers against it to see what each SoC-specific file adds.

## `sources/bpf-next/drivers/ata/ahci_qoriq.c`
- Purpose: Freescale/NXP QorIQ platform glue that programs per-SoC PHY/ecc settings and adds an LS1021A hardreset workaround before using a mostly standard AHCI host.
- Important symbols/config: `enum ahci_qoriq_type` selects several PHY/ecc programming templates inside `ahci_qoriq_phy_init()`. `ecc_initialized` is a static cross-device guard so ECC disable is only done once. `ahci_qoriq_hardreset()` preserves/restores `PORT_CMD` and `PORT_IRQ_STAT` for LS1021A erratum A-009042.
- Dependencies/integration: uses OF or ACPI matching, `ahci_platform_*` host lifecycle, and custom port ops inheriting `ahci_ops`. Optional `"sata-ecc"` resource supplies the ECC register window.
- Risks/quirks: global `ecc_initialized` creates cross-instance state; ordering matters if multiple controllers exist. Probe/resume can fail if ECC programming is required but no ECC resource is available. Hardreset workaround is specific to LS1021A only.
- Study notes: the file is primarily a table-driven PHY register writer; the hardreset override is the main libata-facing behavioral change.

## `sources/bpf-next/drivers/ata/ahci_seattle.c`
- Purpose: AMD Seattle AHCI platform driver with optional SGPIO LED/enclosure-management support layered on top of standard AHCI operation.
- Important symbols/config: `struct seattle_plat_data` stores the SGPIO register window. `seattle_transmit_led_message()` translates AHCI enclosure-management LED messages into per-port SGPIO bits. Two `ata_port_info` variants distinguish plain AHCI from EM-enabled operation.
- Dependencies/integration: uses ACPI match only, generic `ahci_platform_*`, and AHCI EM flags/structures from `ahci.h` such as `EM_MSG_LED_*` and `ahci_em_priv`.
- Risks/quirks: SGPIO support is opportunistic; if resource 1 or port count bits are absent, the driver silently falls back to non-EM behavior. LED state is stored under `ap->lock`, so any EM protocol changes would need concurrency review.
- Study notes: this is a narrow example of extending AHCI through `.transmit_led_message` rather than transport or reset behavior.

## `sources/bpf-next/drivers/ata/ahci_st.c`
- Purpose: STMicroelectronics platform glue handling reset lines, OOB timing register programming, and powered-down suspend/resume semantics.
- Important symbols/config: `struct st_ahci_drv_data` stores three reset controls. `st_ahci_configure_oob()` writes the vendor OOB timing register `ST_AHCI_OOBR`. Host stop/suspend assert power reset and disable generic resources.
- Dependencies/integration: uses reset control, `ahci_platform_*`, and a custom `host_stop`. DT match is just `"st,ahci"`.
- Risks/quirks: reset resources are optional, but behavior varies depending on which ones exist. Probe/resume both depend on re-running OOB configuration after resources come up.
- Study notes: the driver is small but demonstrates a common pattern: platform-specific reset sequencing plus one vendor timing register before generic host activation.

## `sources/bpf-next/drivers/ata/ahci_sunxi.c`
- Purpose: Allwinner platform glue with custom PHY initialization, DMA tuning at engine start, and default PMP disablement because direct-attached disks fail with PMP enabled.
- Important symbols/config: module param `enable_pmp` gates `AHCI_HFLAG_NO_PMP`. `ahci_sunxi_phy_init()` is a long magic-register sequence for PHY power-up/calibration. `ahci_sunxi_start_engine()` programs `AHCI_P0DMACR` before setting `PORT_CMD_START`.
- Dependencies/integration: uses `ahci_platform_get_resources(...AHCI_PLATFORM_GET_RESETS)`, generic platform port ops, and overrides `hpriv->start_engine`. Resume re-enables resources, reruns PHY init, then resumes host.
- Risks/quirks: PHY init is opaque and timing-sensitive. Driver forces `AHCI_HFLAG_32BIT_ONLY`, `NO_MSI`, `YES_NCQ`, and conditionally `NO_PMP`; that combination materially shapes behavior. PMP is user-opt-in because of a known reset bug.
- Study notes: the most important local behavior is that DMA tuning happens at engine start, not just once at probe.

## `sources/bpf-next/drivers/ata/ahci_tegra.c`
- Purpose: NVIDIA Tegra AHCI glue with substantial controller-side bring-up: regulators, powergates, resets, auxiliary register quirks, PHY/electrical tuning, and capability backdoor programming.
- Important symbols/config: `struct tegra_ahci_soc` and `tegra_ahci_priv` encode SoC-specific supply lists, reset topology, devslp support, and register differences. `tegra_ahci_controller_init()` is the main init script. `tegra124_ahci_init()` applies fuse-derived pad calibration.
- Dependencies/integration: uses generic `ahci_platform_get_resources()`, but not generic resource enable flow directly; instead `tegra_ahci_power_on()` wraps regulator/powergate/reset plus `ahci_platform_enable_resources()`. Depends on Tegra PMC/fuse APIs and optional AUX register block.
- Risks/quirks: initialization order is strict and hardware-heavy. Backdoor programming touches class code, capability bits, and PM support flags, so mistakes can misrepresent hardware to upper layers. DevSlp support is forcibly masked on unsupported SoCs via AUX registers.
- Study notes: this is one of the deepest platform drivers here. Read it as controller firmware in C: power on, map FPCI, tune PHY/electrical/OOB, program PCI-visible identity/caps, then hand off to generic AHCI.

## `sources/bpf-next/drivers/ata/ahci_xgene.c`
- Purpose: AppliedMicro X-Gene AHCI driver with extensive hardware-errata handling: custom hard/soft reset behavior, PMP/FBS workarounds, broken interrupt handling, memory-RAM release, and version-specific ops.
- Important symbols/config: `struct xgene_ahci_context` stores extra CSR windows and per-port `last_cmd` / detected class. `xgene_ahci_qc_issue()` restarts the engine after problematic commands and programs `PORT_FBS.DEV` for PMP. `xgene_ahci_irq_intr()` plus `xgene_ahci_handle_broken_edge_irq()` implement a custom IRQ path for v2.
- Dependencies/integration: uses `ahci_platform_get_resources()`, extra MMIO resources for core/diag/AXI/mux blocks, and version selection from OF/ACPI. Two `ata_port_info` variants define v1/v2 behavioral differences.
- Risks/quirks: this file is errata-dense. Hardreset saves/restores cleared port CSRs; softreset retries to distinguish PMP from non-PMP; custom IRQ handling compensates for a broken edge-trigger latch; memory-RAM init and mux selection are prerequisites before normal AHCI bring-up. State in `last_cmd[]` and `class[]` directly affects later command issue behavior.
- Study notes: this is the most controller-specific implementation in the set. Start with `xgene_ahci_probe()`, then `xgene_ahci_hw_init()`, then the reset/issue/IRQ overrides to understand how much of libahci behavior is being patched around silicon bugs.
