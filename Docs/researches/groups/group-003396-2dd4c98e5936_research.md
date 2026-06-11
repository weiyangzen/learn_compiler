## `sources/bpf-next/drivers/ufs/host/ufs-qcom.c`
- Purpose: Qualcomm UFS variant driver layered on `ufshcd`/`ufshcd-pltfrm`, covering bring-up, PHY/reset/clock sequencing, power-mode negotiation, ICC bandwidth voting, optional inline crypto (ICE), debug/testbus, MCQ/ESI, and some HS-G6 equalization/EOM support.
- Important symbols/config: `ufs_hba_qcom_vops` and `ufs_hba_qcom_sa8255p_vops` are the integration points; `ufs_qcom_bw_table` drives interconnect votes by mode/gear/lane; `ufs_qcom_dev_fixups[]` maps vendor quirks; `ufs_qcom_set_caps()`, `ufs_qcom_advertise_quirks()`, and `ufs_qcom_set_host_params()` shape host behavior.
- Dependencies: heavy use of core UFS helpers (`ufshcd_*`, DME get/set, power mode change, MCQ helpers), Linux PHY/clk/reset/gpio/interconnect/runtime PM APIs, and Qualcomm ICE (`qcom_ice_*`) under `CONFIG_SCSI_UFS_CRYPTO`.
- Integration role: `ufs_qcom_probe()` picks variant ops from OF match data and hands control to `ufshcd_pltfrm_init()`. Runtime callbacks manage link startup, HCE enable, suspend/resume, clock scaling, device reset, debug dumps, MCQ resource mapping, and ESI IRQ setup.
- Risks: many paths are HW-version-specific and timing-sensitive; suspend/resume and clock-scaling paths assume correct Hibern8 transitions; `ufs_qcom_config_esi()` allocates MSI IRQs and manually unwinds on partial failure; PHY gear/REINIT logic can silently change negotiated behavior; bandwidth tables clamp out-of-range gear/lane values.
- Study notes: focus on `ufs_qcom_init()`, `ufs_qcom_power_up_sequence()`, `ufs_qcom_pwr_change_notify()`, `ufs_qcom_clk_scale_notify()`, `ufs_qcom_fixup_tx_adapt_l0l1l2l3()`, and MCQ/ESI helpers to understand lifecycle and vendor-specific extensions.

## `sources/bpf-next/drivers/ufs/host/ufs-qcom.h`
- Purpose: Qualcomm UFS private header defining vendor registers, bitfields, MCQ offsets, EOM constants, ICE allocator parameters, host private structs, and small inline helpers.
- Important symbols/config: `struct ufs_qcom_host`, `struct ufs_qcom_drvdata`, `struct ufs_hw_version`; register enums like `REG_UFS_CFG*`, `UFS_MEM_ICE_CFG`; MCQ constants such as `UFS_QCOM_MCQ_CONFIG_OFFSET`; EOM table `sw_rx_fom_eom_coords_g6`.
- Dependencies: includes reset/ICE/UFS core headers and expects many UFS attribute IDs and helper macros from `ufshcd`/`unipro`.
- Integration role: shared contract between `ufs-qcom.c` and the rest of the UFS stack; inline helpers `ufs_qcom_get_controller_revision()`, `ufs_qcom_assert_reset()`, and `ufs_qcom_deassert_reset()` encapsulate register-level behavior.
- Risks: header hardcodes many magic register values and timing-related constants; the local `ceil()` macro is generic and could collide conceptually with other helpers; MCQ offsets assume a specific Qualcomm layout.
- Study notes: read this first when mapping `ufs-qcom.c` register accesses and HW-version branches.

## `sources/bpf-next/drivers/ufs/host/ufs-renesas.c`
- Purpose: Renesas UFS platform variant driver with a large vendor-defined initialization sequence, optional firmware-assisted PHY programming, and SoC-revision fallback paths.
- Important symbols/config: `struct ufs_renesas_priv` stores firmware, calibration bytes, and one-time init state; `UFS_RENESAS_FIRMWARE_NAME` names the external firmware blob; `ufs_renesas_r8a779f0_pre_init()` and `_es10_pre_init()` are the two major PHY init flows.
- Dependencies: `ufshcd_pltfrm`, runtime PM, firmware loader, nvmem calibration cell, SoC revision matching, and many raw register writes/polls via `ufshcd_readl/writel`.
- Integration role: `ufs_renesas_init()` chooses between firmware+calibration flow and ES1.0 fallback, then `ufs_renesas_hce_enable_notify()` runs the pre-init exactly once before HCE.
- Risks: initialization is dominated by opaque magic values and indirect register protocols; fallback logic tolerates missing firmware/calibration by silently using older init; runtime PM is tied into clock setup in a minimal way.
- Study notes: treat the many `write_*_poll()` helpers as a private command language for the controller/PHY. The interesting control flow is `ufs_renesas_init()` plus `ufs_renesas_hce_enable_notify()`.

## `sources/bpf-next/drivers/ufs/host/ufs-rockchip.c`
- Purpose: Rockchip UFS platform driver for `rk3576`, implementing reset, PHY setup, PM policy, and basic UFS variant callbacks.
- Important symbols/config: `ufs_hba_rk3576_vops`; `ufs_rockchip_rk3576_phy_init()` programs both UniPro attributes and MPHY GRF/MMIO registers; `ufs_rockchip_set_pm_lvl()` forces both system/runtime PM defaults to level 5.
- Dependencies: `ufshcd` core, reset/clk/gpio/platform-resource mapping APIs, and helper macros from `ufs-rockchip.h`.
- Integration role: `ufs_rockchip_common_init()` maps controller/PHY resources and acquires clocks/GPIO/reset; `ufs_rockchip_hce_enable_notify()` does controller reset before HCE and DME reset/enable plus PHY init after HCE.
- Risks: PHY init ignores return codes from many `ufshcd_dme_set()` calls; `hba->quirks = ...` overwrites rather than ORs quirks; runtime resume resets the controller before delegating to `ufshcd_runtime_resume()`, which may be fragile if state assumptions change.
- Study notes: the driver is narrow and SoC-specific; most behavior lives in `ufs_rockchip_rk3576_phy_init()` and PM callbacks.

## `sources/bpf-next/drivers/ufs/host/ufs-rockchip.h`
- Purpose: Rockchip private register/attribute definitions and host-private structure for the UFS variant.
- Important symbols/config: lane selectors (`SEL_TX_LANE*`, `SEL_RX_LANE*`), vendor MIB IDs (`VND_TX_*`, `VND_RX_*`), MPHY register offsets (`CMN_REG23`, `TRSV0_REG*`), and `struct ufs_rockchip_host`.
- Dependencies: intended for `ufs-rockchip.c`; assumes Linux GPIO/reset/clk types and UFS core types are visible from includers.
- Integration role: centralizes the controller- and MPHY-specific constants used by the init sequence and PM logic.
- Risks: mostly raw magic numbers with no explanatory comments on electrical meaning; `caps` field exists in the host struct but is not used in the visible implementation.
- Study notes: use as a register legend while following `ufs_rockchip_rk3576_phy_init()`.

## `sources/bpf-next/drivers/ufs/host/ufs-sprd.c`
- Purpose: Unisoc/Spreadtrum UFS platform variant driver for `ums9620`, handling reset/syscon/regulator discovery, PHY bring-up, crypto enable through secure monitor, and Hibern8 refclk control.
- Important symbols/config: `n6_ufs` is the baked-in per-SoC descriptor carrying reset/syscon/vreg names and the variant ops; `ufs_sprd_common_init()` sets generic caps/quirks and parses DT resources; `sprd_ufs_n6_hce_enable_notify()` performs the main pre/post-HCE sequencing.
- Dependencies: `ufshcd_pltfrm`, reset/regmap/regulator APIs, ARM SMCCC for secure crypto enable, and Unipro DME attribute programming.
- Integration role: OF match data passes `n6_ufs.ufs_hba_sprd_vops` into `ufshcd_pltfrm_init()`. Runtime behavior includes device reset, suspend hook, power-change adaptation config, and Hibern8 notifications that toggle reference clock sources in syscon space.
- Risks: several DME operations ignore errors; secure monitor failure disables crypto by clearing `hba->caps`; `ufs_sprd_get_priv_data()` warns but still dereferences `host->priv`; HCE flow retries host enable/reset with fixed delays.
- Study notes: read `ufs_sprd_common_init()`, `ufs_sprd_n6_key_acc_enable()`, `ufs_sprd_n6_phy_init()`, and `sprd_ufs_n6_h8_notify()` to understand the SoC coupling.

## `sources/bpf-next/drivers/ufs/host/ufs-sprd.h`
- Purpose: Unisoc private definitions for vendor MIBs, syscon bits, reset/syscon/vreg indexes, and host/private data structures.
- Important symbols/config: vendor attribute IDs like `RXSQCONTROL`, `CBRATESEL`, `VS_MPHYDISABLE`; secure call ID `SPRD_SIP_SVC_STORAGE_UFS_CRYPTO_ENABLE`; `struct ufs_sprd_priv` embeds reset/syscon/vreg inventories plus a `ufs_hba_variant_ops`.
- Dependencies: coupled to `ufs-sprd.c` and core UFS types.
- Integration role: provides the data-model used to describe per-SoC wiring and resource names, letting `ufs_sprd_common_init()` remain table-driven.
- Risks: the private struct embeds variant ops by value, so match data points into static storage; changes must preserve object lifetime and layout assumptions.
- Study notes: map enum indexes to how `n6_ufs` fills `rci[]`, `sysci[]`, and `vregi[]`.

## `sources/bpf-next/drivers/ufs/host/ufshcd-dwc.c`
- Purpose: small Synopsys DesignWare support library providing common DME attribute programming and link-startup handling for DWC-based UFS hosts.
- Important symbols/config: `ufshcd_dwc_dme_set_attrs()`, `ufshcd_dwc_link_startup_notify()`, and private helpers for HCLK divider programming, link-up check, and UniPro cport connection setup.
- Dependencies: generic `ufshcd` DME APIs plus DWC-specific register IDs from `ufshci-dwc.h` and attribute constants from `ufshcd-dwc.h`.
- Integration role: intended to be called by vendor glue drivers that use a Synopsys core; exported symbols make it reusable across modules.
- Risks: `ufshcd_dwc_link_is_up()` ignores errors from `ufshcd_dme_get()` and treats any non-up value as failure; connection setup is fully hardcoded for cport/application topology.
- Study notes: this file is thin; most value is in the fixed attribute list inside `ufshcd_dwc_connection_setup()`.

## `sources/bpf-next/drivers/ufs/host/ufshcd-dwc.h`
- Purpose: header for DesignWare helper code, defining RMMI/M-PHY attribute IDs, register offsets, FSM enums, and the attribute-value helper struct.
- Important symbols/config: `struct ufshcd_dme_attr_val`, `ufshcd_dwc_link_startup_notify()`, `ufshcd_dwc_dme_set_attrs()`, plus M-PHY register macros like `RX_OVRD_IN_1(n)` and `FW_CALIB_CCFG(n)`.
- Dependencies: UFS core headers and DWC hardware conventions.
- Integration role: shared API/constant layer for DWC-based platform drivers.
- Risks: mostly constant definitions; correctness depends entirely on matching the Synopsys register map.
- Study notes: pair with `ufshci-dwc.h`; this header is about MIB/register semantics, the other about HCI register offsets.

## `sources/bpf-next/drivers/ufs/host/ufshcd-pci.c`
- Purpose: generic PCI glue for UFS HCI plus several Intel-specific platform variants and a QEMU MCQ variant.
- Important symbols/config: `struct intel_host` caches DSM capabilities, LTR values, debugfs, PM state, and optional reset GPIO; multiple `ufs_intel_*_hba_vops` tailor quirks/caps for CNL/EHL/LKF/ADL/MTL; `ufshcd_pci_tbl[]` is the device binding table.
- Dependencies: PCI core, ACPI DSM, runtime/system PM, PM QoS LTR exposure, debugfs, GPIO, and generic `ufshcd` lifecycle helpers.
- Integration role: `ufshcd_pci_probe()` enables the PCI device, maps BAR0, allocates an HBA, selects vops from PCI ID data, and calls `ufshcd_init()`. Intel hooks adjust link startup, crypto enable, power changes, resets, suspend policy, and resume behavior.
- Risks: mixed generic and Intel-specific logic in one file; DSM reset fallback to GPIO changes power-management semantics (`UFSHCD_CAP_DEEPSLEEP`); LTR writes happen under runtime PM get/put; some init paths overwrite PM levels aggressively.
- Study notes: key paths are `ufs_intel_common_init()`, Intel device-reset handling, and the suspend/restore hooks. QEMU MCQ support is much smaller and mostly configures queue register bases.

## `sources/bpf-next/drivers/ufs/host/ufshcd-pltfrm.c`
- Purpose: shared platform-bus glue for non-PCI UFS hosts, plus common helpers for clocks, regulators, OPPs, lane count, host params, and power negotiation.
- Important symbols/config: `ufshcd_pltfrm_init()/remove()` are the main entry points; `ufshcd_parse_clock_info()`, `ufshcd_parse_operating_points()`, and `ufshcd_parse_regulator_info()` populate HBA resources; `ufshcd_negotiate_pwr_params()` and `ufshcd_parse_gear_limits()` implement cross-platform policy.
- Dependencies: device tree, runtime PM, OPP framework, clk/regulator APIs, and core UFS host types.
- Integration role: platform variant drivers call `ufshcd_pltfrm_init(pdev, vops)` and then receive callbacks via `vops`; this file bridges DT-described resources into the generic HBA.
- Risks: DT parsing is permissive in some cases and strict in others; `freq-table-hz` and `operating-points-v2` are mutually exclusive; OPP clock indexing assumes `clock-names` order lines up with indexed OPP frequencies.
- Study notes: this file explains how vendor drivers get clocks/regulators and how host/device power capabilities are reconciled.

## `sources/bpf-next/drivers/ufs/host/ufshcd-pltfrm.h`
- Purpose: public header for the platform-glue helpers and `struct ufs_host_params`.
- Important symbols/config: `struct ufs_host_params` carries preferred PWM/HS gears, lane counts, power modes, HS rate, and desired working mode; exported helpers cover negotiation, default initialization, DT gear-limit parsing, and platform init/remove.
- Dependencies: UFS core types and platform device declarations.
- Integration role: used by vendor UFS drivers such as Qualcomm to store policy and delegate negotiation to common code.
- Risks: semantic split between “host maximum”, “host preference”, and DT-imposed limits is subtle; callers must keep struct fields synchronized with HBA capabilities.
- Study notes: use this as the contract for any vendor `negotiate_pwr_mode` implementation.

## `sources/bpf-next/drivers/ufs/host/ufshci-dwc.h`
- Purpose: tiny DesignWare HCI register-definition header.
- Important symbols/config: `DWC_UFS_REG_HCLKDIV`, divider enum values, and selector-index enum values.
- Dependencies: consumed by `ufshcd-dwc.c` and any DWC-specific PHY/helper code.
- Integration role: separates raw HCI register constants from the higher-level DWC helper logic.
- Risks: minimal; correctness is entirely hardware-map dependent.
- Study notes: mostly a constant table.

## `sources/bpf-next/drivers/uio/Kconfig`
- Purpose: build-time menu for the UIO subsystem and individual userspace-I/O drivers.
- Important symbols/config: `menuconfig UIO` gates the subsystem; each `config UIO_*` defines a concrete driver, dependencies, and user-facing module name/help text.
- Dependencies: standard Kconfig symbols like `PCI`, `HAS_DMA`, `FPGA_DFL`, `IOMMU_SVA`, `HYPERV_VMBUS`.
- Integration role: controls which objects from `drivers/uio/Makefile` are built and documents intended userspace pairing for many drivers.
- Risks: some drivers depend on external userspace tooling not enforced by Kconfig; `UIO_PCI_GENERIC_SVA` adds security/behavior implications by exposing SVA-capable PCI devices to userspace.
- Study notes: use to understand feature surface and which drivers are generic glue versus device-specific.

## `sources/bpf-next/drivers/uio/Makefile`
- Purpose: object build map for the UIO subsystem.
- Important symbols/config: straightforward `obj-$(CONFIG_...) += ...` mappings, including `uio.o` core and optional drivers.
- Dependencies: mirrors `Kconfig` symbols.
- Integration role: ties configuration choices to actual compiled objects.
- Risks: none in logic; just build plumbing.
- Study notes: useful for quickly enumerating which UIO drivers exist in this subtree.

## `sources/bpf-next/drivers/uio/uio.c`
- Purpose: UIO core implementation providing device registration, sysfs layout, interrupt/event delivery, char-device I/O, and mmap support for exported memory/port regions.
- Important symbols/config: `struct uio_device`, per-map/per-port sysfs wrappers, `__uio_register_device()`, `uio_unregister_device()`, `uio_event_notify()`, and file ops `uio_fops`.
- Dependencies: class/cdev/idr infrastructure, sysfs/kobject APIs, threaded IRQs, wait queues, fasync, DMA mapping, and `struct uio_info` callbacks from device drivers.
- Integration role: every UIO driver in this subtree ultimately registers a `uio_info` with this core; userspace sees `/dev/uioX` plus sysfs `maps/` and `portio/` metadata.
- Risks: careful lifetime handling is essential because devices can be unregistered while FDs remain open; mmap behavior depends on `memtype`; DMA-coherent mapping is explicitly discouraged; open/read/write paths rely on driver-provided callbacks being safe under `info_lock`.
- Study notes: follow `__uio_register_device()`, `uio_open()/read()/write()/mmap()`, and `uio_dev_add_attributes()` to understand the UIO ABI exposed to userspace.

## `sources/bpf-next/drivers/uio/uio_aec.c`
- Purpose: UIO PCI driver for an Adrienne Electronics time-code card using port-style access semantics over mapped PCI BAR space.
- Important symbols/config: AEC vendor/device IDs, register offsets like `INT_ENABLE_ADDR`, `INT_MASK_ADDR`, and `MAILBOX`; interrupt handler `aectc_irq()`.
- Dependencies: PCI core, UIO core, ioread/iowrite, shared IRQ support.
- Integration role: probe maps BAR0, fills `uio_info.port[0]` and IRQ handler, enables board interrupts, and registers with UIO.
- Risks: driver exposes I/O-port-like device behavior through UIO with minimal kernel-side validation; failure paths collapse to `-ENODEV` broadly; interrupt handling assumes application clears board state in a device-specific way.
- Study notes: small example of a classic device-specific UIO wrapper.

## `sources/bpf-next/drivers/uio/uio_cif.c`
- Purpose: UIO PCI driver for Hilscher CIF Profibus/DeviceNet cards behind a PLX9030 bridge.
- Important symbols/config: PLX interrupt CSR offset `PLX9030_INTCSR`; device naming based on PCI subdevice IDs; interrupt handler disables the PLX interrupt source.
- Dependencies: PCI core, UIO core, PCI BAR mapping.
- Integration role: exposes BAR0 and BAR2 as UIO memory regions and lets userspace own the device once interrupts are masked/acknowledged.
- Risks: only BAR0 gets `internal_addr`; BAR2 is exported as physical memory only; interrupt acknowledge is minimal and device-specific userspace must restore state.
- Study notes: compare with `uio_aec.c` to see the standard “mask IRQ in kernel, do everything else in userspace” model.

## `sources/bpf-next/drivers/uio/uio_dfl.c`
- Purpose: generic UIO binding for selected Intel DFL features, exporting their MMIO region directly to userspace.
- Important symbols/config: `uio_dfl_probe()`, `uio_dfl_ids[]`, and the simple physical map setup into `uioinfo->mem[0]`.
- Dependencies: DFL bus framework and UIO core.
- Integration role: minimal resource-to-UIO adapter; no IRQ support yet (`UIO_IRQ_NONE`).
- Risks: userspace gets direct MMIO access with no in-kernel protocol enforcement; feature ID table is selective and static.
- Study notes: one of the smallest UIO drivers here; useful as a template for memory-only devices.

## `sources/bpf-next/drivers/uio/uio_dmem_genirq.c`
- Purpose: generic platform UIO driver that combines fixed MMIO regions with dynamic DMA-coherent regions allocated on first open, plus generic IRQ masking/unmasking.
- Important symbols/config: `struct uio_dmem_genirq_platdata`; open/release allocate/free `UIO_MEM_DMA_COHERENT` regions; `uio_dmem_genirq_handler()` disables IRQ in the controller and leaves hardware ack to userspace.
- Dependencies: platform devices, runtime PM, DMA coherent allocation, IRQ APIs, optional DT instantiation, and platform data `struct uio_dmem_genirq_pdata`.
- Integration role: exposes a reusable userspace-driver shell for simple devices that need dynamic buffers as well as MMIO; runtime PM is tied to open/close reference count.
- Risks: device drivers/userspace must coordinate hardware-level interrupt ack correctly; dynamic regions consume slots from `MAX_UIO_MAPS`; open/close allocation logic depends on refcount and `DMEM_MAP_ERROR` sentinel handling.
- Study notes: key pieces are probe-time region enumeration and the first-open/last-close DMA buffer lifecycle.

## `sources/bpf-next/drivers/uio/uio_fsl_elbc_gpcm.c`
- Purpose: UIO driver for peripherals on Freescale eLBC in GPCM mode, with optional type-specific behavior for netX51/52.
- Important symbols/config: `struct fsl_elbc_gpcm`; sysfs attributes `reg_br`/`reg_or` allow controlled BR/OR tuning; `setup_periph()` installs type-specific hooks; `get_of_data()` and `check_of_data()` validate DT bank/addressing.
- Dependencies: OF address/IRQ parsing, eLBC controller registers (`fsl_lbc.h`), UIO core, optional `CONFIG_UIO_FSL_ELBC_GPCM_NETX5152`.
- Integration role: maps a local-bus chip-select window into UIO and optionally provides interrupt masking for known peripherals.
- Risks: sysfs writes can modify live bus timing registers within constraints; incorrect DT BR/OR values can misconfigure hardware; only limited peripheral-specific logic is implemented.
- Study notes: notable for combining UIO with safe-ish runtime register retuning and explicit bus-controller configuration.

## `sources/bpf-next/drivers/uio/uio_hv_generic.c`
- Purpose: generic Hyper-V VMBus UIO driver exposing ring buffers, interrupt/monitor pages, and optional send/receive GPADL buffers to userspace.
- Important symbols/config: `struct hv_uio_private_data`; mappings `TXRX_RING_MAP`, `INT_PAGE_MAP`, `MON_PAGE_MAP`, `RECV_BUF_MAP`, `SEND_BUF_MAP`; callbacks `hv_uio_irqcontrol()`, `hv_uio_channel_cb()`, `hv_uio_rescind()`, `hv_uio_new_channel()`.
- Dependencies: Hyper-V VMBus internals, UIO core, vmalloc/GPADL setup, sysfs ring helpers from the Hyper-V bus code.
- Integration role: userspace can bind arbitrary VMBus devices and directly interact with channels and shared buffers; primary channel is opened on first UIO open and closed on last release.
- Risks: very high userspace trust model; rescind handling changes device lifetime and sets `info.irq = 0` so reads fail with `-EIO`; networking devices allocate large buffers and establish GPADLs, so failure handling matters.
- Study notes: this is a richer UIO transport adapter rather than a simple BAR exporter; study open/close, rescind, and ring mmap preparation.

## `sources/bpf-next/drivers/uio/uio_mf624.c`
- Purpose: UIO PCI driver for the Humusoft MF624 DAQ card with IRQ masking/unmasking support and three BAR-backed regions.
- Important symbols/config: BAR0 interrupt/status register `INTCSR`; helpers `mf624_disable_interrupt()`, `mf624_enable_interrupt()`, `mf624_irq_handler()`, and `mf624_irqcontrol()`.
- Dependencies: PCI core, UIO core, MMIO mapping.
- Integration role: probe maps BAR0/BAR2/BAR4 into `uio_info.mem[]`, registers a shared IRQ handler, and lets userspace re-enable interrupts via `write()`.
- Risks: repeated `ioread32()` calls in handler can race with hardware changes; comments note datasheet/BAR mismatch, so BAR assumptions are empirical; userspace must manage interrupt re-enable correctly.
- Study notes: another representative UIO device driver, but with explicit `irqcontrol` support rather than one-way masking only.
