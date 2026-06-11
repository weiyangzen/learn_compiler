## `sources/bpf-next/drivers/pci/controller/pcie-apple.c`
- Purpose: Apple SoC PCIe root-complex driver for ECAM-capable hardware. Most logic is not config-space emulation but controller bring-up, per-port IRQ handling, MSI setup, and RID-to-SID programming for IOMMU integration.
- Important symbols: `struct hw_info` abstracts T8103 vs T602x register layout differences; `struct apple_pcie` owns global MSI state and port list; `struct apple_pcie_port` owns per-port MMIO, PHY, IRQ domain, and SID map.
- MSI path: `apple_msi_init()` builds a parent MSI domain from DT `msi-ranges`; `apple_msi_domain_alloc/free()` allocate vectors from a bitmap; `apple_msi_compose_msg()` always targets `CONFIG_PCIE_APPLE_MSI_DOORBELL_ADDR`.
- Port bring-up: `apple_pcie_setup_port()` gets reset GPIO, maps port/PHY resources, enables app clock/refclk, applies PCIe timing delays around PERST#, waits for `PORT_STATUS_READY`, installs chained IRQ handling, probes usable RID/SID entries by write/readback, starts LTSSM, and waits briefly for link-up.
- Integration: `apple_pcie_enable_device()` and `apple_pcie_disable_device()` map/unmap requester IDs to stream IDs using `iommu-map`; `apple_pcie_get_port()` ties an enumerated device back to the physical root port by matching the upstream root port slot.
- Risks/study notes: `pcie->event` is global and reinitialized per port, so link-up waiting is serialized and only safe because port setup is done sequentially here. RID/SID capacity is discovered at runtime and may differ from the table’s guessed maximum. `BUILD_BUG_ON(upper_32_bits(DOORBELL_ADDR))` means the effective MSI doorbell must stay below 4GB for current port programming paths.

## `sources/bpf-next/drivers/pci/controller/pcie-aspeed.c`
- Purpose: Aspeed PCIe root-complex driver for AST2600 and AST2700, including host setup, manual config-TLP generation, INTx/MSI interrupt domains, and per-port DT parsing.
- Important symbols: `struct aspeed_pcie` is the host state; `struct aspeed_pcie_port` tracks child ports with clock/PHY/PERST resources; `struct aspeed_pcie_rc_platform` selects SoC-specific setup hooks, register offsets, range mapping, and fixed MSI address.
- Config access: AST2600 uses descriptor-driven H2X TX/RX transactions via `aspeed_ast2600_conf()`, while AST2700 splits root-port CFGI access from downstream CFGE access. Root-bus slot constraints are hard-coded (`PCI_SLOT(devfn) != 8` for AST2600, `devfn != 0` for AST2700).
- IRQ/MSI: `aspeed_pcie_init_irq_domain()` creates a linear INTx domain and an MSI parent domain. `aspeed_pcie_intr_handler()` demuxes INTx plus two 32-bit MSI banks; AST2700 uses `clear_msi_twice` as an explicit hardware workaround.
- Bring-up: platform `setup()` programs AHBC/SCU/syscon state, resets H2X, enables bridge paths, and selects the right `pci_ops`; `aspeed_pcie_parse_dt()` walks child `device_type = "pci"` nodes, gets per-port clock/PHY/reset, asserts/deasserts PERST, and initializes the port.
- Integration: `aspeed_pcie_map_ranges()` maps the first MEM window from `host->windows`; probe wires MMIO, resets, platform setup, DT child ports, IRQ domains, shared IRQ, then calls `pci_host_probe()`.
- Risks/study notes: INTx ack writes the enable register, so its semantics are hardware-specific and easy to misread during review. The config engines are timeout-heavy and return synthesized PCI error responses on failure. Error unwind after partial per-port initialization is thin in this file, so resource lifetime relies heavily on devm and reset state left by the hardware.

## `sources/bpf-next/drivers/pci/controller/pcie-brcmstb.c`
- Purpose: Broadcom STB PCIe RC driver covering many SoC families, with substantial logic for reset sequencing, inbound/outbound window programming, MSI, power management, SSC/clkreq tuning, and optional error reporting.
- Important symbols: `struct pcie_cfg_data` is the central SoC capability table (offsets, quirks, reset hooks, post-setup, inbound window count, error-report support). `struct brcm_pcie` is the RC instance. `struct brcm_msi` owns the internal MSI controller state.
- Mapping logic: `brcm_pcie_get_inbound_wins()` derives inbound BAR windows from `dma-ranges` and optional `brcm,scb-sizes`; `set_inbound_win_registers()` programs BAR/UBUS remaps; `brcm_pcie_set_outbound_win()` maps host windows downstream. The code is strict about power-of-two size/alignment rules.
- Bring-up: `brcm_pcie_setup()` resets the bridge, configures SerDes/MISC control, programs inbound/outbound windows, fixes class code, optionally limits lanes, disables L0s if requested, chooses MSI target address, and runs any SoC `post_setup()`. `brcm_pcie_start_link()` then deasserts PERST#, optionally forces max generation, configures clkreq mode, optionally enables SSC via MDIO, and reports final link speed/width.
- MSI: `brcm_pcie_enable_msi()` selects legacy 8-vector vs modern 32-vector layout based on hardware revision, creates a parent MSI domain, installs a chained IRQ handler, and programs MSI BAR/data registers.
- PM and lifecycle: add/remove bus callbacks optionally power downstream regulators; suspend/resume enter L23, assert PERST#, stop PHY, rearm/reset RESCAL, and restore regulators/MSI; remove tears down root bus, notifiers, link, PHY, and clocking.
- Error reporting: for SoCs with `has_err_report`, die/panic notifiers call `brcm_pcie_dump_err()` to decode outbound config/memory access fault registers while holding `bridge_lock`.
- Risks/study notes: this file’s behavior is highly DT- and SoC-table-dependent, so reading `pcie_cfg_data` first is the fastest way to orient. `pcie->sr` stores one downstream regulator bundle on the host object, which is enough for the visible add/remove path but is easy to over-assume as per-device state. Legacy MSI placement and inbound window sizing are tightly coupled to address map constraints.

## `sources/bpf-next/drivers/pci/controller/pcie-hisi-error.c`
- Purpose: ACPI/GHES-based error handler for HiSilicon HIP PCIe controller errors, with optional automatic port recovery for recoverable events.
- Important symbols: `hisi_pcie_sec_guid` identifies vendor GHES records; `struct hisi_pcie_error_data` mirrors firmware payload fields and validity bitmap; `HISI_PCIE_PORT_ID/Core` macros translate firmware port numbering into the ACPI reset method’s expected arguments.
- Error intake: `hisi_pcie_notify_error()` filters GHES notifications by GUID and by the device’s `socket` property, then hands matching records to `hisi_pcie_handle_error()`.
- Logging/recovery: `hisi_pcie_handle_error()` prints only fields whose validity bits are set, dumps up to 33 `ERR_MISC_*` registers, and if severity is `recoverable` invokes `hisi_pcie_port_do_recovery()`.
- Recovery flow: locate the ACPI PCI root bridge, resolve the root-port `pci_dev` from segment/bus/devfn, hot-remove it, invoke ACPI method `RST` through `hisi_pcie_port_reset()`, sleep 1 second per PCIe reset timing guidance, then rescan the root bus.
- Integration: probe only registers an APEI/GHES vendor-record notifier via `devm_ghes_register_vendor_record_notifier()`. Matching is ACPI-only (`HISI0361`).
- Risks/study notes: recovery assumes the firmware’s port identifier maps cleanly onto a root-port slot and that ACPI `RST` exists and succeeds. There is no throttling or deduplication around repeated GHES notifications, so repeated recoverable errors could cause repeated hot-remove/rescan cycles.

## `sources/bpf-next/drivers/pci/controller/pcie-iproc-bcma.c`
- Purpose: BCMA glue driver that instantiates the common iProc PCIe host logic on Broadcom BCMA-discovered devices.
- Important symbols: `bcma_pcie2_fixup_class()` is an early PCI fixup forcing the class code for specific Broadcom device IDs; `iproc_bcma_pcie_map_irq()` routes legacy INTx through `bcma_core_irq(bdev, 5)`.
- Bring-up: `iproc_bcma_pcie_probe()` allocates a host bridge/private `iproc_pcie`, points it at BCMA MMIO and physical base addresses, creates one fixed 128MB MEM window from `bdev->addr_s[0]`, requests bus resources, installs the IRQ mapper, and delegates everything else to `iproc_pcie_setup()`.
- Integration: this file is intentionally thin; all link, config-space, MSI, and teardown logic lives in the shared iProc core (`pcie-iproc.c`) and header.
- Risks/study notes: the BCMA path hard-codes a single MEM aperture and one IRQ mapping scheme, so platform variation must be handled by the BCMA fabric description rather than here.

## `sources/bpf-next/drivers/pci/controller/pcie-iproc-msi.c`
- Purpose: Internal MSI implementation for iProc PCIe controllers that use event queues and chained GIC IRQs instead of a built-in external MSI controller.
- Important symbols: `struct iproc_msi` owns register tables, vector bitmap, DMA-backed event queues, IRQ groups, and MSI address programming; `struct iproc_msi_grp` binds one GIC IRQ to one event queue.
- Allocation model: `iproc_msi_irq_domain_alloc/free()` manage a parent MSI domain backed by a bitmap. On SMP, vectors are allocated in CPU-grouped blocks so `iproc_msi_irq_set_affinity()` can retarget by rewriting `data->hwirq` to a CPU-specific sibling.
- Event processing: `iproc_msi_handler()` drains queue head/tail pointers, decodes each queue entry back to a canonical hwirq via `decode_msi_hwirq()`, and dispatches into the MSI domain.
- Hardware programming: `iproc_msi_enable()` programs event queue DMA pages and MSI write pages, then enables each queue; some platforms also require explicit bits in `IPROC_MSI_INTS_EN`.
- Integration: `iproc_msi_init()` is called by the common iProc core after DT MSI discovery. It validates the controller type, IRQ count, and CPU divisibility assumptions, allocates coherent memory, builds the MSI domain, binds chained handlers, and enables the block. `iproc_msi_exit()` reverses that.
- Risks/study notes: affinity support assumes the number of MSI host IRQs is at least the number of CPUs and is divisible by it after truncation. Multi-MSI allocations are rejected on SMP (`nr_cpus > 1 && nr_irqs > 1`). The file mutates the global `iproc_msi_parent_ops.supported_flags` when only one CPU exists, so behavior is not strictly instance-local.

## `sources/bpf-next/drivers/pci/controller/pcie-iproc-platform.c`
- Purpose: platform-device front-end for the shared iProc PCIe core.
- Important symbols: OF match table maps compatibles to `enum iproc_pcie_type`; `iproc_pltfm_pcie_probe()` fills a shared `struct iproc_pcie` from platform resources and DT properties before handing off to the common core.
- Configuration: `brcm,pcie-ob` plus `brcm,pcie-ob-axi-offset` enables software outbound-window programming; presence of `dma-ranges` enables inbound mapping. Optional PHY is fetched as `"pcie-phy"`.
- Integration: PAXC/PAXC_V2 suppress legacy INTx mapping by clearing `map_irq`; everything else is delegated to `iproc_pcie_setup()`. Remove/shutdown call the shared helpers.
- Risks/study notes: the match `.data` values are enum constants cast through pointer/integer conversions. When outbound mapping is requested, missing `brcm,pcie-ob-axi-offset` is fatal very early.

## `sources/bpf-next/drivers/pci/controller/pcie-iproc.c`
- Purpose: shared iProc PCIe host implementation used by both BCMA and platform wrappers, covering register-layout selection, config-space access, reset/link sequencing, OB/IB mapping, MSI steering, and host enumeration.
- Important symbols/configuration: register offset tables (`iproc_pcie_reg_*`) and map tables (`paxb*_ob_map`, `paxb_v2_ib_map`) describe per-revision hardware. `iproc_pcie_rev_init()` converts `iproc_pcie_type` into enabled behaviors such as `ep_is_internal`, `iproc_cfg_read`, `has_apb_err_disable`, `need_msi_steer`, and mapping capabilities.
- Config access: root-complex config uses indirect registers; endpoint config uses `IPROC_PCIE_CFG_ADDR/DATA`. `iproc_pcie_config_read()` implements a retry workaround for `CFG_RETRY_STATUS` and patches broken PAXC capability chains in `iproc_pcie_fix_cap()`. It also rejects reads of unconfigured PFs on affected PAXC parts by spotting stale device ID `0x168e`.
- Address translation: `iproc_pcie_setup_ob()` partitions MEM windows across OARR/OMAP windows according to controller-supported sizes; `iproc_pcie_setup_ib()` maps `dma_ranges` into IARR/IMAP regions, requiring exact size/type/alignment matches from the hardware tables.
- MSI: `iproc_pcie_msi_enable()` finds the MSI node from `msi-parent`/`msi-map`, optionally steers to GICv3 ITS for PAXB_V2/PAXC_V2, then tries to instantiate the internal iProc MSI controller. `iproc_pcie_paxc_v2_msi_steer()` can also disable broken MSI parsing via early fixups.
- Bring-up/lifecycle: `iproc_pcie_setup()` initializes/powers the PHY, pulses PERST, clears stale mappings, optionally programs OB/IB windows, checks link and RC mode, enables INTx, optionally enables MSI, then calls `pci_host_probe()`. Remove shuts down root bus, MSI, and PHY. Early PCI fixups repair bridge class/MPSS and disable problematic parsing on specific device IDs.
- Risks/study notes: the mapping code is strict and can fail on fragmented or non-power-of-two resource layouts. `CFG_RETRY_STATUS` can theoretically collide with real config data, and the retry workaround only partially distinguishes that case. Many safety properties on PAXC/PAXC_V2 depend on silicon-specific quirks rather than generic PCI behavior, so reading the fixups alongside `iproc_pcie_rev_init()` is useful.

## `sources/bpf-next/drivers/pci/controller/pcie-iproc.h`
- Purpose: shared public header for the iProc PCIe subsystem.
- Important symbols: `enum iproc_pcie_type` distinguishes BCMA/PAXB/PAXC generations; `struct iproc_pcie_ob` and `struct iproc_pcie_ib` carry mapping capabilities; `struct iproc_pcie` is the central state block used by all iProc source files.
- Integration role: this is the contract between glue drivers (`pcie-iproc-platform.c`, `pcie-iproc-bcma.c`), the common core (`pcie-iproc.c`), and MSI support (`pcie-iproc-msi.c`). It also provides compile-time stubs when `CONFIG_PCIE_IPROC_MSI` is disabled.
- Study notes: the comments explain the architectural difference between PAXB (external endpoint RC wrapper) and PAXC (internal emulated endpoint RC wrapper), which drives many conditionals in the implementation.
- Risks: `struct iproc_pcie` exposes many behavior booleans instead of a single capability object, so correct initialization order matters. MSI APIs are optional behind `CONFIG_PCIE_IPROC_MSI`, so callers must tolerate `-ENODEV`.

## `sources/bpf-next/drivers/pci/controller/pcie-mediatek-gen3.c`
- Purpose: MediaTek/Airoha Gen3 PCIe root-complex driver with controller-specific power sequencing, address translation tables, MSI/INTx interrupt domains, and suspend/resume support.
- Important symbols/configuration: `struct mtk_gen3_pcie_pdata` selects SoC-specific power-up logic, PHY reset names, SYS_CLK ready timing, and flags such as `SKIP_PCIE_RSTB`. `struct mtk_gen3_pcie` holds clocks, resets, PHY, IRQ domains, 8 MSI sets, and resource/translation state.
- Config/model: config accesses are synthesized by programming `PCIE_CFGNUM_REG` with bus/devfn/byte-enable info before generic config reads/writes. `mtk_pcie_startup_port()` sets RC mode, optional max generation and lane width restrictions, class code, MSI capture addresses, disables DVFS voltage requests, builds ATR translation windows from host resources, powers devices, and waits for link-up.
- IRQs/MSI: linear INTx domain plus a parent MSI domain spanning `8 * 32` vectors. `mtk_pcie_irq_handler()` demuxes controller status bits into INTx or per-set MSI handlers; per-vector ack/mask/unmask is done through each MSI set’s status/enable registers.
- Power flow: generic `mtk_pcie_power_up()` toggles PHY/MAC resets, powers PHY, enables runtime PM and clocks; `mtk_pcie_en7581_power_up()` has a distinct sequence with PBus syscon programming, different reset timing, and equalization preset programming because EN7581 cannot safely use the normal PE_RSTB flow.
- PM: suspend requests link-off/L2, powers endpoints down, saves IRQ masks, and powers the block off; resume reruns SoC power-up, restarts the port, and restores IRQ masks.
- Risks/study notes: the ATR builder can exhaust the maximum 8 tables on fragmented resource layouts. Link failure diagnostics rely on LTSSM state decoding, which is useful when bring-up stalls. Probe’s `pci_pwrctrl_create_devices()` error branch has an unreachable `dev_err_probe()` after `goto`, so failures there will not log through that call site.
