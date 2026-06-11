## `sources/bpf-next/drivers/pci/controller/pci-mvebu.c`
Marvell Armada/Dove/Kirkwood PCIe host driver implementing a virtual multi-root topology on a single Linux root bus. It compensates for non-compliant root-port config space by combining direct MMIO register programming with `pci_bridge_emul` for the root bridge and raw config cycles for downstream devices.

Important symbols/configuration: `struct mvebu_pcie` owns shared apertures and per-port state; `struct mvebu_pcie_port` tracks per-controller MMIO, clocks, reset GPIO, INTx domain, MBUS windows, and emulated bridge state. Key flows are `mvebu_pcie_setup_hw()`, window management via `mvebu_pcie_{setup,add,set,del}_windows()`, bridge emulation callbacks in `mvebu_pci_bridge_emul_*`, and DT parsing/power-up in `mvebu_pcie_parse_port()` and `mvebu_pcie_probe()`.

Dependencies/integration: tightly coupled to Marvell MBUS (`mv_mbus_*`), DT PCI parsing, `pci_bridge_emul`, chained IRQ/irqdomain APIs, GPIO reset, clocks, and host bridge core (`pci_host_probe`). It exports a synthetic bus 0 containing all root ports, then routes accesses to the real per-port host bridge based on BDF and secondary/subordinate ranges.

Risks: window updates are explicitly non-atomic; old DTs lacking named `intx` IRQs degrade to shared/unmask-all INTx behavior; bridge BAR/class/header quirks mean generic config-space expectations would be wrong without emulation; suspend/resume restores only selected state then re-runs setup; skipped/failed ports remain absent rather than failing the whole controller.

Study notes: the long topology comment in `probe()` is the key design rationale. Focus on the emulated-vs-hardware split: root-port config accesses use `pci_bridge_emul`, child buses use `PCIE_CONF_ADDR/DATA`, and MBUS window programming mirrors bridge window registers.

## `sources/bpf-next/drivers/pci/controller/pci-rcar-gen2.c`
Renesas R-Car Gen2 internal PCI host driver for a built-in PCI bus/USB OHCI/EHCI device behind an AHB-PCI bridge. It is a small host implementation centered on fixed register programming rather than generic ECAM.

Important symbols/configuration: `struct rcar_pci` stores bridge MMIO, memory/config resources, and one IRQ. `rcar_pci_cfg_base()` maps only root-bus/function-0 accesses and only a few slots, reflecting fixed hardware layout. `rcar_pci_setup()` configures power/reset, AHB/PCI windows, arbiter, BARs, PCI command bits, and interrupt enables. Optional debug-only error IRQ support lives in `rcar_pci_err_irq()`/`rcar_pci_setup_errirq()`.

Dependencies/integration: uses runtime PM, platform resources, DT PCI host bridge resource parsing, and generic config read/write. The driver sets `PCI_REASSIGN_ALL_BUS`, initializes hardware, and then hands off to `pci_host_probe()`.

Risks: the config mapper only supports root bus and a narrow slot range; unsupported device topology would be invisible. Window sizing falls back to 256 MB with a warning for unknown DMA range sizes. Runtime PM is enabled/get-synced but this file shows no corresponding teardown path.

Study notes: the key thing to understand is the bridge window model: one PCI-AHB inbound window for system memory and one AHB-PCI outbound window for the built-in USB registers/config area. This is a fixed-function host, not a general multi-device RC.

## `sources/bpf-next/drivers/pci/controller/pci-tegra.c`
Large NVIDIA Tegra PCIe host controller driver spanning Tegra20 through Tegra186, with SoC-specific PHY, crossbar, link-training, power, MSI, and debugfs support. It uses a 4 KiB remapped config aperture for non-root buses and direct root-port MMIO for bus 0.

Important symbols/configuration: `struct tegra_pcie_soc` is the main per-SoC behavior table controlling lane topology, PLL/pads registers, link workarounds, MSI base encoding, clamp thresholds, Gen2 support, and PHY programming style. Core flows are config mapping in `tegra_pcie_map_bus()`, translations in `tegra_pcie_setup_translations()`, controller/power sequencing in `tegra_pcie_{power_on,enable_controller,enable_ports}`, PHY handling in `tegra_pcie_{phys_get,phy_power_on}`, MSI domain support in `tegra_pcie_msi_*`, and PM in `tegra_pcie_pm_{suspend,resume}`.

Dependencies/integration: depends on clocks, resets, regulators, per-port or legacy PHYs, Tegra powergating/cpuidle/PMC hooks, MSI parent-domain infrastructure, chained IRQs, PCI fixups, pinctrl PM states, and DT child nodes describing ports/lane counts. Integration with host bridge core is conventional after extensive SoC bring-up.

Risks: many SoC conditionals make behavior highly configuration-sensitive; partial failures during per-port enable remove ports from the list, so topology is dynamic; suspend/resume must preserve MSI/AFI/PHY ordering carefully; link training uses retry/timeouts and firmware workaround logic that can mask marginal hardware issues. MSI coherent mask is forced to 32-bit to accommodate endpoints, which matters for DMA assumptions.

Study notes: read this in layers. First understand the config-space model and AFI BAR translations. Then study power/PHY sequencing, then MSI, then SoC tables. The `parse_dt()` lane packing and `get_xbar_config()` logic explain how DT lane assignments become AFI crossbar mode.

## `sources/bpf-next/drivers/pci/controller/pci-thunder-ecam.c`
Cavium Thunder ECAM quirk layer over generic ECAM, primarily emulating/fixing config space for Thunder pass-1/pass-2 devices and bridges. It overrides reads/writes to synthesize Enhanced Allocation capability content and protect fixed BARs.

Important symbols/configuration: `thunder_ecam_config_read()` is the main dispatcher, choosing generic reads vs emulation based on header type, revision, capability layout, and device IDs. `handle_ea_bar()` synthesizes EA entries from real BAR state. `thunder_ecam_p2_config_read()` fixes missing node bits in high EA base fields. Writes are filtered by `thunder_ecam_config_write()` to ignore BAR and SR-IOV BAR writes.

Dependencies/integration: plugs into generic `pci_ecam_map_bus` via `pci_thunder_ecam_ops` and optionally `pci_host_common_probe` for OF hosts. It also compiles under ACPI quirk contexts.

Risks: logic is heavily device-ID and pass-specific; wrong assumptions would produce fabricated capability chains or BAR semantics. BAR probing temporarily writes `0xffffffff` to live BARs during emulation. This layer deliberately diverges from hardware-visible config space, so debugging requires remembering which fields are synthetic.

Study notes: the key idea is “ECAM plus fixups”, not a standalone host driver. Focus on the EA capability synthesis and why BARs are forced to zero: hardware uses fixed addresses that Linux must not resize or relocate.

## `sources/bpf-next/drivers/pci/controller/pci-thunder-pem.c`
Cavium Thunder PEM host quirk/driver for roots whose own bridge config space is not accessible through normal generic ECAM semantics. It special-cases bridge device access through PEM sideband registers while using generic ECAM for downstream devices.

Important symbols/configuration: `struct thunder_pem_pci` stores PEM MMIO base plus synthesized EA fragments. `thunder_pem_bridge_read()` and `thunder_pem_bridge_write()` implement 32-bit sideband config cycles via `PEM_CFG_RD/WR`, including synthesized MSI-X/EA content and write masking for W1C/read-only bits. `thunder_pem_init()` computes the fixed MSI-X BAR EA entry from the PEM resource. Two ECAM op tables exist: platform OF and ACPI.

Dependencies/integration: uses `pci_ecam` core with a non-standard `THUNDER_PCIE_ECAM_BUS_SHIFT`; ties into `pci-host-common` platform probing; under ACPI it may derive PEM resources from `_CRS` or legacy segment/node formulas.

Risks: bridge emulation is register- and offset-specific up to 2 KiB only; partial-width writes require read-modify-write and careful W1C masking; legacy ACPI resource derivation depends on segment/node numbering conventions. The synthetic EA/MSI-X data means config-space views are curated, not literal.

Study notes: separate “bridge device on first bus” from “real endpoints behind it.” The bridge path is the interesting part; generic config access remains in place for non-root buses.

## `sources/bpf-next/drivers/pci/controller/pci-v3-semi.c`
Driver for the V3 Semiconductor local-bus-to-PCI bridge as used on systems like ARM Integrator/AP. It programs a small number of overlapping local-bus windows and temporarily steals one window for PCI config cycles.

Important symbols/configuration: `struct v3_pci` tracks controller/register mappings plus cached memory aperture addresses. `v3_map_bus()` expands non-prefetchable window 0 to 512 MB, repurposes window 1 for config space, then `v3_unmap_bus()` restores normal mappings after each config access. `v3_pci_setup_resource()` configures outbound local-bus windows for MEM/IO; `v3_pci_parse_map_dma_ranges()` configures inbound PCI-to-host DMA apertures; `v3_irq()` logs/clears bridge and local-bus errors.

Dependencies/integration: depends on host bridge window lists, DT `dma-ranges`, optional Integrator syscon integration, clock enablement, and standard host probing. It uses direct register programming rather than generic ECAM/map-bus abstractions.

Risks: correctness depends on overlapping-window priority behavior documented in comments; config accesses are stateful and restore mappings afterward, so concurrent assumptions would be fragile; resource sizes are rigidly validated, especially 256 MB outbound windows and 16 MB config space. Integrator-specific reset/mailbox logic is special-case hardware knowledge.

Study notes: the long comment block is essential. Understand the temporary remap trick first; everything else is conventional resource programming around that limitation.

## `sources/bpf-next/drivers/pci/controller/pci-versatile.c`
Minimal ARM Versatile FPGA PCI host driver. It maps config windows, identifies the onboard PCI core by scanning slots, self-configures that core, and then exposes standard PCI enumeration.

Important symbols/configuration: global `versatile_pci_base`/`versatile_cfg_base[]` back simple config access in `versatile_map_bus()`. Boot-time parameter `pci_slot_ignore=` populates `pci_slot_ignore`; probe also sets it for the discovered FPGA core slot. `versatile_pci_probe()` programs inbound/outbound memory maps, enables master/memory/invalidate on the local core, sets BARs to SDRAM base, writes `PCI_SELFID`, and uses a sentinel `PCI_INTERRUPT_LINE` write to tell QEMU to use correct IRQ mapping.

Dependencies/integration: uses DT platform resources, host bridge window list, generic config read/write32, and `PCI_REASSIGN_ALL_BUS`. No explicit MSI/INTx domain management is present here.

Risks: file uses global static MMIO bases, so it is effectively single-instance. It assumes the Versatile PCI core can be found by fixed ID/class scan across 32 slots. The QEMU compatibility write is subtle and easy to miss if debugging interrupt behavior.

Study notes: this is mostly board glue. The most interesting parts are the self-discovery of the local FPGA PCI core and the slot-ignore mechanism for both user-specified and self-owned devices.

## `sources/bpf-next/drivers/pci/controller/pci-xgene-msi.c`
Standalone APM X-Gene v1 MSI controller driver that exposes a PCI MSI parent domain over a banked MSI termination block. It partitions MSI frames across CPUs so affinity changes only require recomposing MSI messages, not atomically changing both address and data.

Important symbols/configuration: `struct xgene_msi` stores MMIO base, target address, bitmap allocator, GIC IRQs, and inner MSI domain. `compute_hwirq()` encodes frame/index/data into a reduced logical vector space. `xgene_compose_msi_msg()` maps effective affinity to frame address. `xgene_msi_isr()` walks frame-level pending bits (`MSIINTn`) and per-index pending bits (`MSInIRx`) to dispatch domain IRQs.

Dependencies/integration: relies on chained GIC IRQs, MSI parent-domain helpers (`msi_create_parent_irq_domain`), DT matching, CPU affinity APIs, and the separate X-Gene PCIe host driver expecting this domain to exist.

Risks: vector capacity is intentionally reduced from raw hardware capability to make migration safe; there is a single global controller pointer (`xgene_msi_ctrl`), so multi-instance support is not apparent. IRQ affinity is statically assigned per frame/GIC IRQ and marked `IRQ_NO_BALANCING`, which is a policy choice tied to the hardware model.

Study notes: the important conceptual piece is the frame-to-CPU partitioning described in comments. Read `compute_hwirq()` and `xgene_compose_msi_msg()` together.

## `sources/bpf-next/drivers/pci/controller/pci-xgene.c`
APM X-Gene PCIe root-complex driver for the host bridge itself. It configures outbound windows, inbound DMA apertures, custom config access, clocking, and link reporting; ACPI uses ECAM wrappers while OF uses this platform driver directly.

Important symbols/configuration: `struct xgene_pcie` stores CSR/config bases, clock, link state, and IP version. Config-space routing is through `xgene_pcie_map_bus()`, which writes `RTDID` and chooses type-0 vs type-1 via `xgene_pcie_get_cfg_base()`. `xgene_pcie_setup_ob_reg()` and `xgene_pcie_map_ranges()` build outbound IO/MEM windows; `xgene_pcie_setup_ib_reg()` and `xgene_pcie_parse_map_dma_ranges()` program inbound ranges using three PIM/IBAR regions. `xgene_pcie_config_read32()` includes a v1 RRS visibility quirk fix.

Dependencies/integration: uses clocks, DT `dma-ranges`, PCI host bridge windows, optional ACPI `pci_ecam_ops`, and the separate `pci-xgene-msi` domain readiness check. The OF probe refuses to bind until MSI parent setup is present when configured.

Risks: inbound mapping supports only constrained size classes via `xgene_pcie_select_ib_reg()`; mis-sized `dma-ranges` are warned or rejected. BAR0/1 of the RC are hidden because they back host translations, so generic assumptions about RC config space do not hold. ACPI and OF paths share concepts but use different plumbing.

Study notes: understand this as two planes: outbound translation (`OMR*`, config BAR) and inbound DMA translation (`PIM*`, `IBAR*`). The RRS quirk in `xgene_pcie_config_read32()` is a good example of why host config reads are wrapped.

## `sources/bpf-next/drivers/pci/controller/pcie-altera-msi.c`
Altera PCIe MSI support driver that provides an MSI parent domain over a simple 32-vector vector-slave region and CSR status/mask registers. Endpoints target a per-vector MMIO address; reading that address clears the interrupt.

Important symbols/configuration: `struct altera_msi` holds CSR/vector mappings, vector physical base, allocation bitmap, domain, and chained IRQ. `altera_irq_domain_alloc/free()` manages vector ownership and hardware mask bits. `altera_compose_msi_msg()` encodes the message address as `vector_phy + hwirq * 4`, with MSI data equal to the vector number. `altera_msi_isr()` scans `MSI_STATUS`, dummy-reads the vector slot to clear, then dispatches the inner domain IRQ.

Dependencies/integration: uses MSI parent-domain helpers, chained IRQs, DT `num-vectors`, and platform resources named `csr` and `vector_slave`. It is intended to back the Altera PCIe root-port driver or compatible endpoint routing.

Risks: capacity is fixed by DT and capped by `MAX_MSI_VECTORS`; there is no per-vector affinity handling. Clearing relies on dummy reads from vector space, so mapping correctness is critical. Removal tears down masks and chained handler but assumes a single domain instance per device.

Study notes: the MSI model is unusually direct: each vector has its own target address. Read `compose_msi_msg()` and ISR clearing together.

## `sources/bpf-next/drivers/pci/controller/pcie-altera.c`
Altera/Intel FPGA PCIe root-port host driver spanning multiple hardware generations. Older generations tunnel config cycles as crafted TLPs through CRA registers; newer ones can access root-port/endpoint config space via mapped HIP register windows.

Important symbols/configuration: `struct altera_pcie_data`/`struct altera_pcie_ops` define the per-generation behavior matrix, including TLP format codes, cap offsets, link-status method, config-access methods, and ISR flavor. Core paths are `_altera_pcie_cfg_{read,write}()` with root-port vs endpoint split, TLP packet helpers (`get_tlp_header()`, `tlp_cfg_dword_*`, `tlp_*packet`), link retraining in `altera_pcie_retrain()`, and INTx domain/chained IRQ handling in `altera_pcie_isr()` or `aglx_isr()`.

Dependencies/integration: depends on DT-matched per-generation data tables, PCI host bridge core, irqdomain/chained IRQ APIs, and platform resources `Cra` plus `Hip` for v2/v3. It creates an INTx domain only; MSI is handled by the separate `pcie-altera-msi.c` driver.

Risks: root bus number is mutable and updated when `PCI_PRIMARY_BUS` changes, so config-routing logic depends on software keeping that consistent. TLP-based config access has retry/timeout sensitivity and relies on correct SOP/EOP framing. BAR0 on the RC is hidden because it backs DMA/MSI routing, so enumeration must not size it. v3 interrupt handling is AER-centric rather than generic INTx status scanning.

Study notes: first identify the generation from `of_match`, then read only the corresponding ops/data path. The split between “TLP-synthesized config cycles” for v1/v2 and “direct local/targeted config window” for v3 is the major architectural distinction.
