# Research: sources/bpf-next/drivers/pci/controller/pci-host-generic.c

Source group: `group-002949-998c08b89966`
Grouped report: `Docs/researches/groups/group-002949-998c08b89966_research.md`

Exact per-file section was not found in the grouped report; the full grouped report is retained below.

## `sources/bpf-next/drivers/pci/controller/mobiveil/pcie-mobiveil-host.c`
- Purpose: Mobiveil PCIe root-port host-side bring-up, config-space mapping, INTx/MSI interrupt handling, DT parsing, and final `pci_host_probe()` handoff.
- Important symbols: `mobiveil_pcie_map_bus()` selects RC config space vs endpoint config window and programs `PAB_AXI_AMAP_PEX_WIN_L(WIN_NUM_0)` for downstream config access; `mobiveil_host_init()` enables PIO paths, sets bus numbers, configures inbound/outbound windows, and fixes bridge class code; `mobiveil_pcie_isr()` demuxes shared INTx/MSI status and drains MSI FIFO.
- Dependencies: Heavily depends on register helpers/macros and window programming from `pcie-mobiveil.h` / `pcie-mobiveil.c`; uses Linux PCI host bridge, irqdomain, chained IRQ, and MSI parent-domain infrastructure.
- Integration role: Central host-controller logic used by the platform probe file; fills `bridge->sysdata`/`bridge->ops`, initializes interrupt domains, brings link up via `mobiveil_bringup_link()`, then exposes the root bus.
- Risks: Config access assumes serialized page/window programming (“relies on `pci_lock`”); MSI handling trusts `msi_data` as domain hwirq without range validation here; INTx clear/mask logic is register-race sensitive and protected only for mask register updates; DT window-count defaults silently to `MAX_PIO_WINDOWS`.
- Study notes: Follow call chain `mobiveil_pcie_host_probe()` -> `mobiveil_host_init()` -> `mobiveil_pcie_interrupt_init()` -> `pci_host_probe()`. For interrupts, compare INTx domain (`bit + 1` mapping) vs MSI domain (`msi_data` direct mapping).

## `sources/bpf-next/drivers/pci/controller/mobiveil/pcie-mobiveil-plat.c`
- Purpose: Minimal platform-driver wrapper that allocates a PCI host bridge plus private `struct mobiveil_pcie`, then delegates to common host logic.
- Important symbols: `mobiveil_pcie_probe()` uses `devm_pci_alloc_host_bridge()` with private storage and assigns `pcie->rp.bridge`; OF match only accepts `"mbvl,gpex40-pcie"`.
- Dependencies: Depends entirely on `mobiveil_pcie_host_probe()` from the common Mobiveil host file and standard OF/platform driver infrastructure.
- Integration role: Entry point binding DT device instances to the reusable Mobiveil host implementation.
- Risks: No controller-specific overrides are installed here (`rp.ops`/`ops` remain whatever was preinitialized elsewhere); platform file contributes no remove path because it is `builtin_platform_driver`.
- Study notes: This file is intentionally thin; most behavior lives in `pcie-mobiveil-host.c` and `pcie-mobiveil.c`.

## `sources/bpf-next/drivers/pci/controller/mobiveil/pcie-mobiveil.c`
- Purpose: Low-level Mobiveil controller helpers for paged CSR access, generic register read/write, inbound/outbound window programming, and link polling.
- Important symbols: `mobiveil_pcie_sel_page()` and `mobiveil_pcie_comp_addr()` implement the controller’s paged register addressing scheme above `0xc00`; `program_ib_windows()` / `program_ob_windows()` write translation-window registers and increment configured-window counters; `mobiveil_bringup_link()` polls LTSSM.
- Dependencies: Uses macros/constants from `pcie-mobiveil.h`, Linux MMIO helpers, and optional platform ops (`pcie->ops->link_up`).
- Integration role: Shared utility layer under the Mobiveil host logic; all CSR accesses in other Mobiveil files funnel through these helpers.
- Risks: Page selection is global mutable controller state, so any unsynchronized concurrent CSR access to paged registers would be hazardous; window-size programming uses `~(size - 1)` and assumes power-of-two/aligned sizes from callers.
- Study notes: The page-selection mechanism is the key hardware quirk. When tracing a register access, determine whether the offset is direct (`< PAGED_ADDR_BNDRY`) or remapped through `PAGE_SEL`.

## `sources/bpf-next/drivers/pci/controller/mobiveil/pcie-mobiveil.h`
- Purpose: Shared ABI/header for the Mobiveil driver family: register layout, bitfields, constants, data structures, and inline CSR accessors.
- Important symbols: Register families for AXI/PEX address mapping, interrupt status, MSI offsets, LTSSM state, page-selection helpers, window types, and timing constants; structs `mobiveil_pcie`, `mobiveil_root_port`, `mobiveil_msi`, plus optional ops hooks.
- Dependencies: Pulls in Linux PCI/MSI/IRQ types and `../../pci.h` helpers.
- Integration role: Defines the controller contract used by all Mobiveil source files; the inline `mobiveil_csr_read{b,w,l}` / write variants are the standard access path.
- Risks: Many limits are compile-time fixed here (`PCI_NUM_MSI` = 16, `MAX_PIO_WINDOWS` = 8, `IB_WIN_SIZE` = 256 GiB); if hardware variants differ, callers must override behavior via ops or DT counts.
- Study notes: The register macros encode the controller’s windowed register blocks (`PAB_REG_ADDR`, `PAB_EXT_REG_ADDR`), which is important for understanding how per-window programming works.

## `sources/bpf-next/drivers/pci/controller/pci-aardvark.c`
- Purpose: Full Marvell Armada 3700 Aardvark host-controller driver with custom PIO config transactions, emulated root bridge config space, outbound window setup, MSI/INTx/PME IRQ domains, PHY/reset handling, and remove path.
- Important symbols: `advk_pcie_setup_hw()` programs controller mode, MSI, default outbound behavior, and interrupts; `advk_pcie_rd_conf()` / `advk_pcie_wr_conf()` issue config TLPs through PIO registers and handle retry/UR/CA/RRS completion semantics; `advk_sw_pci_bridge_init()` sets up `pci_bridge_emul`; IRQ domains split into legacy INTx, MSI inner domain, and root-port domain for PME/AER.
- Dependencies: Uses `pci-bridge-emul`, generic MSI parent domains, PHY, GPIO reset, OF PCI windows, and controller-specific MMIO register layout.
- Integration role: Self-contained host controller that emulates missing Type 1 bridge semantics in software while exposing a Linux PCI root bus.
- Risks: PIO engine is fragile when link is down or a prior transfer is still running; code explicitly guards against controller lockups and external aborts. Window configuration requires power-of-two/aligned splits and errors out on leftover ranges. Root-port config is partly emulated, so capability behavior comes from both hardware and software.
- Study notes: The file’s core design is “real endpoint config via PIO, root bridge config via emulation.” Trace reads/writes separately for root bus vs downstream bus. The RRS handling in `advk_pcie_check_pio_status()` is a notable PCIe-spec compliance detail.

## `sources/bpf-next/drivers/pci/controller/pci-ftpci100.c`
- Purpose: Faraday FTPC100 host bridge driver handling legacy config-space accesses, DMA-range programming, optional cascaded INTx domain, clock setup, and root-bus scan.
- Important symbols: `faraday_res_to_memcfg()` converts resource size/base into controller encoding for memory windows; `faraday_raw_pci_read_config()` / write issue CONFIG1 cycles through `FTPCI_CONFIG` and `FTPCI_DATA`; IRQ support uses `FARADAY_PCI_CTRL2` status/mask bits and an irqdomain when `variant->cascaded_irq` is true.
- Dependencies: Uses host-bridge resource lists (`windows`, `dma_ranges`), OF interrupt-controller child node, clocks `PCLK` and `PCICLK`, and standard PCI scan helpers.
- Integration role: Legacy non-ECAM host driver that programs bridge-side address decode from DT resources, then scans/assigns/adds devices manually.
- Risks: Resource sizes must map exactly to a small fixed encoding set; extra DMA ranges beyond three are ignored; config accesses do not appear to reject nonexistent slots explicitly; cascaded IRQ setup depends on child interrupt-controller DT node presence.
- Study notes: Compare bridge window configuration vs DMA-range configuration: both use the same encoding helper but write different registers. Probe also opportunistically upgrades the PCI bus clock to 66 MHz if capability and clock allow.

## `sources/bpf-next/drivers/pci/controller/pci-host-common.c`
- Purpose: Reusable library for simple ECAM/CAM host controllers that only need standard `pci_host_probe()` wiring around `pci_ecam_create()`.
- Important symbols: `pci_host_common_ecam_create()` resolves `reg` and bus-range resources, creates `struct pci_config_window`, and registers a devm cleanup action; `pci_host_common_init()` binds the ECAM window and `pci_ecam_ops` into a host bridge and marks `bridge->msi_domain = true`; `pci_host_common_probe()` fetches ops from OF match data.
- Dependencies: Requires OF `reg` plus bus resource in `bridge->windows`, and a `struct pci_ecam_ops` provider.
- Integration role: Common plumbing used by generic host-controller drivers like `pci-host-generic.c`.
- Risks: Strict dependency on correctly populated DT resources; no custom quirk handling beyond what the supplied `pci_ecam_ops` provides.
- Study notes: This file is infrastructure, not hardware-specific logic. The key extension point is the `pci_ecam_ops` object supplied by match data.

## `sources/bpf-next/drivers/pci/controller/pci-host-common.h`
- Purpose: Header for the common ECAM host-controller helper API.
- Important symbols: Declares `pci_host_common_probe()`, `pci_host_common_init()`, `pci_host_common_remove()`, and `pci_host_common_ecam_create()`.
- Dependencies: Forward-declares `struct pci_ecam_ops`; implementation lives in `pci-host-common.c`.
- Integration role: Shared interface consumed by generic/simple host drivers.
- Risks: None in-file; it is declarations only.
- Study notes: Useful as the concise surface area for the ECAM helper layer.

## `sources/bpf-next/drivers/pci/controller/pci-hyperv-intf.c`
- Purpose: Tiny exported interface layer that lets other drivers use Hyper-V PCI config-block read/write/invalidate callbacks through a shared ops table.
- Important symbols: Global `struct hyperv_pci_block_ops hvpci_block_ops`; exported wrappers `hyperv_read_cfg_blk()`, `hyperv_write_cfg_blk()`, `hyperv_reg_block_invalidate()`.
- Dependencies: Depends on `struct hyperv_pci_block_ops` definition from Hyper-V headers and on `pci-hyperv.c` to populate the ops at module init.
- Integration role: ABI bridge between the main Hyper-V PCI frontend and consumers needing the paravirtual config-block side channel.
- Risks: Returns `-EOPNOTSUPP` if the main Hyper-V PCI driver has not registered the callbacks or has been unloaded.
- Study notes: This file has no controller logic; it is effectively a stable export shim.

## `sources/bpf-next/drivers/pci/controller/pci-hyperv.c`
- Purpose: Hyper-V paravirtual PCI root-bus frontend implementing protocol negotiation, config-space access via MMIO/hypercalls, dynamic device discovery/ejection over VMBus, MSI domain setup, bridge-window allocation via VMBus MMIO, suspend/resume, and optional config-block side channel.
- Important symbols: 
  - Protocol/message layer: large set of packed message structs, `hv_pci_protocol_negotiation()`, `hv_pci_onchannelcallback()`.
  - Bus/device tracking: `struct hv_pcibus_device`, `struct hv_pci_dev`, state machine `hv_pcibus_state`, ordered workqueue for BUS_RELATIONS/eject processing.
  - Config access: `_hv_pcifront_read_config()` / write switch between direct MMIO window and `HVCALL_MMIO_{READ,WRITE}` path.
  - IRQ/MSI: architecture-specific root-domain hookup (`x86_vector_domain` or arm64 GIC hierarchy), `hv_compose_msi_msg()` asks host to create interrupt translations, `hv_pcie_init_irq_domain()` builds MSI parent domain.
  - Resource flow: `survey_child_resources()`, `prepopulate_bars()`, `hv_pci_allocate_bridge_windows()`, `hv_send_resources_allocated()` / released.
- Dependencies: Deeply tied to Hyper-V/VMBus, hypercall ABI, Linux PCI core/MSI domain APIs, ACPI/OF on arm64, workqueues, and VMBus MMIO allocators.
- Integration role: Presents each Hyper-V vPCI channel as a Linux PCI root bridge with synthetic domain number, dynamically discovered children, and host-mediated interrupt/resource mapping.
- Risks: High concurrency complexity: channel callback, requestor IDs, tasklets, workqueue ordering, and suspend/remove races are all explicitly managed. Several paths protect stack-based completion packets from late callbacks. BAR/resource setup depends on host-reported `probed_bar[]` semantics. Multi-MSI reuse and retargeting are subtle and architecture-dependent.
- Study notes: Read in layers: 1) VMBus protocol structs and negotiation, 2) device-list/workqueue lifecycle, 3) config/MMIO model, 4) MSI composition/retargeting, 5) probe/remove/suspend/resume orchestration. This file is more a virtual bus transport driver than a conventional MMIO PCIe host controller.

## `sources/bpf-next/drivers/pci/controller/pci-ixp4xx.c`
- Purpose: Intel IXP4xx PCI host-controller driver using indirect config cycles, local controller-config-port accesses, static 64 MiB memory/DMA window programming, and ARM abort handling for PCI faults.
- Important symbols: `ixp4xx_pci_read_indirect()` / write program non-posted indirect transaction registers; `ixp4xx_config_addr()` builds type 0/type 1 config addresses with the controller’s unusual root-bus device encoding; `ixp4xx_crp_*` helpers access the controller’s own config space; probe programs BAR windows, retry timeout, endianness/byte-lane settings, and enables master/memory.
- Dependencies: Uses DT resource lists from `pci_host_bridge`, raw MMIO accessors for CPU-endian controller registers, ARM fault hook when `CONFIG_ARM`, and standard PCI host probe.
- Integration role: Legacy embedded host bridge driver that directly initializes controller hardware and then exposes a scanned PCI bus.
- Risks: Strong hardware assumptions: memory and DMA windows must each be exactly 64 MiB; IO mapping address must be 256-byte aligned; erratum handling for IXP42x repeatedly hammers config reads; ARM abort-hook singleton makes this inherently global-ish for the platform.
- Study notes: The endian comment is critical: controller registers use native-endian raw access, but downstream PCI device accesses stay little-endian. Also note the distinction between NP indirect transactions and CRP local config accesses.

## `sources/bpf-next/drivers/pci/controller/pci-loongson.c`
- Purpose: Loongson host-controller support covering DT-probed config-window hosts and ACPI ECAM initialization, plus multiple PCI fixups/quirks for Loongson bridges/devices.
- Important symbols: 
  - Quirks: bridge class correction, `no_inc_mrrs` setup, MIPS-only MRRS clamp to 256, interrupt pin rewrite for several onboard devices, MSI enable quirk for one host bridge.
  - Config mapping: `pci_loongson_map_bus()` chooses CFG0 or CFG1 mappings, enforces per-platform device filtering via flags, and hides known nonexistent functions/devices.
  - Platform data: `struct loongson_pci_data` flags (`FLAG_CFG0`, `FLAG_CFG1`, `FLAG_DEV_FIX`, `FLAG_DEV_HIDDEN`) plus per-platform `pci_ops`.
- Dependencies: Uses generic PCI config readers/writers, OF PCI IRQ mapping fallback to legacy line values, and ACPI `pci_ecam_ops` integration when enabled.
- Integration role: Shared front-end for several Loongson host implementations, mostly specializing config-space address translation and platform/device quirks rather than full link/interrupt hardware management.
- Risks: Device-hiding rules are heuristic/platform-specific; CFG0 only supports conventional space while CFG1 is needed for extended config; OF and ACPI paths initialize `struct loongson_pci` differently, so tracing `bus->sysdata` handling matters.
- Study notes: Separate the file into two concerns: 1) early/final PCI fixups affecting discovered devices, and 2) config-window mapping logic for DT/ACPI host bridges. The ACPI path reuses ECAM infrastructure but overrides mapping through `cfg->priv`.
