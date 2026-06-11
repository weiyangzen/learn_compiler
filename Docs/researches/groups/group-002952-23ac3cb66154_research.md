## `sources/bpf-next/drivers/pci/controller/pcie-mediatek.c`
- Purpose: MediaTek PCIe root-complex driver covering multiple SoC generations, with separate config-space access paths for v1 and v2 hardware, per-port bring-up, IRQ/INTx/MSI setup, runtime PM, and suspend/resume.
- Important symbols/configuration: `struct mtk_pcie_soc` selects `ops`, `startup`, `setup_irq`, and quirk bits like `MTK_PCIE_FIX_CLASS_ID`, `MTK_PCIE_FIX_DEVICE_ID`, `MTK_PCIE_NO_MSI`, `MTK_PCIE_SKIP_RSTB`. `struct mtk_pcie_port` holds per-port clocks/resets/PHY/IRQ domains. V2 config TLP programming is built around `PCIE_CFG_HEADER{0,1,2}`, `PCIE_APP_TLP_REQ`, and `mtk_pcie_check_cfg_cpld()`.
- Dependencies: Linux PCI host bridge core, OF/device-tree helpers, clocks/resets/PHY, `regmap`/`syscon` for shared configuration registers, irqdomain/MSI library, runtime PM.
- Integration role: `mtk_pcie_probe()` allocates a `pci_host_bridge`, parses ports from DT, powers the subsystem, enables live ports, assigns `host->ops`, then calls `pci_host_probe()`. SoC match data selects the generation-specific behavior and quirks.
- Risks: `mtk_pcie_enable_port()` frees/removes ports on link failure, so later code must tolerate the port list shrinking dynamically. MSI address generation uses `virt_to_phys(port->base + PCIE_MSI_VECTOR)`, explicitly limited to 32-bit on some SoCs. `host->msi_domain = !!(pcie->soc->quirks & MTK_PCIE_NO_MSI);` looks easy to misread because it stores a boolean in a field usually carrying a domain pointer.
- Study notes: Compare `mtk_pcie_startup_port()` vs `mtk_pcie_startup_port_v2()` first; that split explains most register differences. The v2 IRQ path is self-contained and worth tracing from `mtk_pcie_setup_irq()` to `mtk_pcie_intr_handler()`.

## `sources/bpf-next/drivers/pci/controller/pcie-mt7621.c`
- Purpose: MT7621/related Ralink-style MediaTek PCIe host driver with simple root-port config access, explicit RC/endpoint reset sequencing, per-port PHY control, and DT-driven multi-port enumeration.
- Important symbols/configuration: `struct mt7621_pcie_port` tracks one port’s base, clock, PHY, reset lines, optional GPIO reset, slot, and `enabled` state. Config access uses `PCI_CONF1_EXT_ADDRESS()` through `RALINK_PCI_CONFIG_ADDR/DATA`. Reset polarity depends on `resets_inverted`, selected via `soc_device_match()` for revision `"E2"`.
- Dependencies: OF child parsing for ports, reset controls, GPIO descriptors, clocks, PHY framework, PCI host bridge core.
- Integration role: `mt7621_pcie_probe()` parses DT resources, initializes/reset-sequences ports, disables unused links, programs MEM/IO windows via host resources, then registers a standard `pci_host_bridge`.
- Risks: Byte/word config writes are not abstracted; config helpers assume direct 32-bit controller access. Port 1 is treated specially in `mt7621_pcie_init_ports()` (`slot == 1` bypasses PHY init), so behavior is hardware-specific and non-obvious. Failure paths sometimes drop ports from the list without freeing all resources explicitly, relying on devm and later reset cleanup.
- Study notes: The bring-up flow is easiest to understand in order: `parse_dt` -> `reset_assert/deassert` -> `init_ports` -> `enable_ports`. Watch the slot-0/slot-1 coupling around PHY power-off when links are absent.

## `sources/bpf-next/drivers/pci/controller/pcie-rcar-ep.c`
- Purpose: Renesas R-Car PCIe endpoint controller driver implementing the `pci_epc_ops` interface: config header programming, BAR/inbound mapping, outbound window mapping, MSI/INTx raising, and endpoint start/stop.
- Important symbols/configuration: `struct rcar_pcie_endpoint` embeds common `struct rcar_pcie` plus outbound window state, inbound BAR-to-ATU mapping, and function limits. `rcar_pcie_ep_hw_init()` switches hardware to endpoint mode and rewrites core PCIe capabilities to endpoint form. Fixed EPC features reserve BAR1/3/5 implicitly by making BAR0/2/4 fixed 64-bit windows.
- Dependencies: Shared helper layer in `pcie-rcar.[ch]`, runtime PM, endpoint controller core (`pci_epc`, `pci_epf_header`, `pci_epc_multi_mem_init`), platform resources named `memory%u`.
- Integration role: Creates an EPC device, initializes outbound memory windows from platform resources, allocates inbound/outbound bookkeeping, then exposes endpoint services to endpoint functions through `rcar_pcie_epc_ops`.
- Risks: `rcar_pcie_ep_clear_bar()` calls `rcar_pcie_set_inbound(..., bar, false)` rather than using `atu_index`; that is easy to question because set-path uses `idx = ep->bar_to_atu[bar]`. Outbound mapping requires exact match of `phys_base` in `rcar_pcie_ep_get_window()`, so partial/sub-window mapping support is intentionally narrow.
- Study notes: Read this together with `pcie-rcar.c` and `pcie-rcar.h`; the endpoint driver is mostly policy/state management over shared inbound/outbound programming primitives.

## `sources/bpf-next/drivers/pci/controller/pcie-rcar-host.c`
- Purpose: Renesas R-Car PCIe root-complex driver with custom config access, MSI domain management, outbound/inbound address translation setup, PHY-family-specific initialization, link speed changes, and power-management resume handling.
- Important symbols/configuration: `struct rcar_pcie_host` embeds shared `struct rcar_pcie`, optional PHY, bus clock, MSI state, and a SoC-specific PHY init callback. `rcar_pcie_config_access()` is the core config-space engine, including the special case that binds RC self-config to device 0 on the root bus. MSI handling is built around `struct rcar_msi`, `rcar_msi_domain_ops`, and `msi_create_parent_irq_domain()`.
- Dependencies: Shared `pcie-rcar` helpers, irqdomain/MSI core, regulators, runtime PM, optional generic PHY or hardcoded PHY register sequences depending on SoC match.
- Integration role: Probe enables supplies/runtime PM/resources, initializes PHY/hardware, optionally enables MSI, then registers the PCI host bridge. Resume code reprograms inbound DMA windows and MSI target state.
- Risks: ARM-only `*_workaround()` assembly exists because config accesses can fault asynchronously; this indicates hardware fragility around config transactions. `rcar_pcie_resume()` logs link-up after only re-running PHY init and inbound mapping, without obviously re-running full `rcar_pcie_hw_init()`, so suspend/resume semantics rely on retained controller state. `LIST_HEAD(res);` in `rcar_pcie_hw_enable()` is unused.
- Study notes: The file has three separable concerns: config access, PHY init, and MSI. Understanding `rcar_pcie_config_access()` and `rcar_pcie_hw_init()` gives most of the RC behavior.

## `sources/bpf-next/drivers/pci/controller/pcie-rcar.c`
- Purpose: Shared low-level register helpers for R-Car host and endpoint drivers: raw read/write, read-modify-write, link/PHY readiness polling, and generic inbound/outbound mapping programming.
- Important symbols/configuration: `rcar_rmw32()` applies masked subword updates based on `where & 3`. `rcar_pcie_wait_for_phyrdy()` and `rcar_pcie_wait_for_dl()` implement simple polling loops with fixed timeouts. `rcar_pcie_set_outbound()` and `rcar_pcie_set_inbound()` encode the controller’s ATU register programming model.
- Dependencies: Only `pcie-rcar.h`, Linux delay/PCI helpers, and MMIO accessors.
- Integration role: Utility layer used by both `pcie-rcar-host.c` and `pcie-rcar-ep.c`; it centralizes the register encoding that higher layers depend on.
- Risks: `rcar_rmw32()` is a generic RMW helper, so it carries the usual adjacent-RW1C caveat if used on such registers. `rcar_pcie_set_outbound()` computes masks in 128-byte units and assumes resource sizes/power-of-two rounding are valid for hardware expectations.
- Study notes: This is the best place to decode how the host and endpoint drivers translate Linux resources into controller windows.

## `sources/bpf-next/drivers/pci/controller/pcie-rcar.h`
- Purpose: Shared register map, bit definitions, constants, common struct declarations, and helper prototypes for the R-Car PCIe host/endpoint drivers.
- Important symbols/configuration: Defines config/control registers (`PCIECAR`, `PCIECCTLR`, `PCIECDR`, `PCIETCTLR`, `PCIEMSIFR`, etc.), inbound/outbound mapping registers, capability-space offsets/macros (`RCONF`, `REXPCAP`, `RVCCAP`), link-state bits, and limits like `RCAR_PCI_MAX_RESOURCES` and `MAX_NR_INBOUND_MAPS`.
- Dependencies: Linux kernel macros/types (`BIT`, `GENMASK`, `struct resource_entry`, `struct device`).
- Integration role: ABI-like contract inside this driver family; both host and endpoint implementations assume these offsets/macros are stable and correct.
- Risks: Hardware-specific limits are embedded here, especially `MAX_NR_INBOUND_MAPS 6`; higher layers assume paired entries for 64-bit inbound mappings, so exhaustion can happen quickly. The header mixes root-port and endpoint register concepts, so misuse across modes would be easy.
- Study notes: Keep this open while reading the `.c` files; many “magic” register writes there are directly named here.

## `sources/bpf-next/drivers/pci/controller/pcie-rockchip-ep.c`
- Purpose: Rockchip PCIe endpoint controller driver implementing EPC operations, BAR programming, outbound ATU management, MSI/INTx generation, link-training control, and PERST#-driven link state transitions.
- Important symbols/configuration: `struct rockchip_pcie_ep` extends common `rockchip_pcie` with outbound region bookkeeping, a reserved outbound region for MSI/INTx writes, PERST# state, and delayed work for link training. BAR setup uses `ROCKCHIP_PCIE_CORE_EP_FUNC_BAR_CFG{0,1}` plus inbound BAR address registers. `rockchip_pcie_ep_hide_broken_msix_cap()` edits capability chaining to suppress unusable MSI-X exposure.
- Dependencies: Shared `pcie-rockchip.h` and common helpers from `pcie-rockchip.c`, endpoint controller core, GPIO IRQ handling for PERST#, delayed work, DT properties `rockchip,max-outbound-regions` and `max-functions`.
- Integration role: Creates a PCI EPC, initializes endpoint-visible memory windows, powers/initializes common Rockchip PCIe hardware in EP mode, then notifies EP functions via `pci_epc_init_notify()`.
- Risks: Outbound mappings are tied to 1 MiB regions by `rockchip_ob_region(addr)`, so overlapping or misaligned EP mappings can easily collide. MSI sending dynamically reprograms the special IRQ outbound region when the target function/address changes, so concurrent MSI traffic from multiple functions would be sensitive. INTx toggling uses a fixed 1 ms delay justified only by vague TRM guidance.
- Study notes: The PERST#/link-training state machine is central: `start` may only enable training, while actual link-up notification comes later via GPIO or delayed polling.

## `sources/bpf-next/drivers/pci/controller/pcie-rockchip-host.c`
- Purpose: Rockchip AXI PCIe root-complex driver with custom config access for self vs downstream devices, ATU programming for MEM/IO/message space, interrupt handling for subsystem/client/legacy INTx, regulator/power control, and suspend/resume.
- Important symbols/configuration: `rockchip_pcie_host_init_port()` performs reset, port init, Gen1 then optional Gen2 retraining, lane shutdown, vendor/class programming, and optional ASPM capability trimming. Config access is split between `rockchip_pcie_rd/wr_own_conf()` and `_other_conf()`. ATU programming happens through `rockchip_pcie_prog_ob_atu()` and `rockchip_pcie_prog_ib_atu()`.
- Dependencies: Shared Rockchip helper/header layer, regulators, GPIO PERST#, IRQ domains/chained IRQs, host bridge window lists.
- Integration role: Probe parses DT/resources, enables clocks and rails, brings up link, builds INTx domain and ATU mappings, maps a message region, installs IRQs, and hands off to `pci_host_probe()`.
- Risks: `rockchip_pcie_wr_own_conf()` uses unsafe 32-bit RMW for subword writes and explicitly notes possible corruption of adjacent RW1C bits. `rockchip_pcie_cfg_atu()` assumes MEM and IO windows exist and may consume many 1 MiB regions; region budgeting matters. Suspend enters L2 by sending PME_TURN_OFF and can fail if the link does not transition in time.
- Study notes: The resource-window programming path is worth tracing from Linux `bridge->windows` into outbound regions and `msg_bus_addr`; that explains how config, IO, MEM, and message traffic are multiplexed.

## `sources/bpf-next/drivers/pci/controller/pcie-rockchip.c`
- Purpose: Shared Rockchip PCIe helper layer for DT/resource parsing, reset/PHY/clock bring-up, PHY lookup, PHY teardown, and region-0 reprogramming for configuration transactions.
- Important symbols/configuration: `rockchip_pcie_parse_dt()` is the common resource loader for both RC and EP modes, handling different required memory resources (`axi-base` vs `mem-base`), APB base, PHYs, resets, GPIOs, lane count, and link generation. `rockchip_pcie_init_port()` performs reset sequencing, mode selection, training/conf enable bits, PHY power-on, PLL lock polling, and final core reset release.
- Dependencies: `pcie-rockchip.h`, resets, bulk clocks, GPIO, OF properties, PHY framework, platform resources.
- Integration role: This is the common substrate both `pcie-rockchip-host.c` and `pcie-rockchip-ep.c` build on; it encapsulates hardware bring-up independent of PCI host vs endpoint role.
- Risks: `rockchip_pcie_get_phys()` requires either one legacy PHY or all per-lane PHYs; partial lane PHY presence is not tolerated. `rockchip_pcie_init_port()` powers on all four PHY slots up front and relies on later logic to power unused lanes off. Region-0 config-access reprogramming in `rockchip_pcie_cfg_configuration_accesses()` mutates shared outbound state, so callers must serialize config traffic externally.
- Study notes: Read this before either host or endpoint file; it explains shared fields like `is_rc`, `phys[]`, reset arrays, and clock handling.

## `sources/bpf-next/drivers/pci/controller/pcie-rockchip.h`
- Purpose: Common Rockchip PCIe register/bit definitions, address-translation constants, resource/reset naming, controller state struct, inline MMIO helpers, and exported helper prototypes.
- Important symbols/configuration: Defines client, core-control, RC/EP config, inbound/outbound ATU, MSI/MSI-X capability, and message-routing registers. `struct rockchip_pcie` centralizes APB/AXI bases, PHYs, reset arrays, regulator handles, PERST GPIO, lane info, IRQ domain, message region, RC/EP mode, and endpoint memory resource. Reset name arrays `rockchip_pci_pm_rsts[]` and `rockchip_pci_core_rsts[]` form the ABI for `devm_reset_control_bulk_get_exclusive()`.
- Dependencies: Linux clk/reset/regulator/PCI headers and hw bitfield helpers.
- Integration role: Shared contract between `pcie-rockchip.c`, `pcie-rockchip-host.c`, and `pcie-rockchip-ep.c`.
- Risks: The header defines `ROCKCHIP_PCIE_AT_MIN_NUM_BITS`, `ROCKCHIP_PCIE_AT_MAX_NUM_BITS`, and `ROCKCHIP_PCIE_AT_SIZE_ALIGN` twice, which is harmless if identical but noisy and easy to miss. Many ATU constants assume 1 MiB region sizing, which shapes both EP and RC address translation logic.
- Study notes: The `HWORD_SET_BIT`/`HWORD_CLR_BIT` macros explain the unusual write-mask semantics of `PCIE_CLIENT_CONFIG` and related client registers.

## `sources/bpf-next/drivers/pci/controller/pcie-rzg3s-host.c`
- Purpose: Renesas RZ/G3S/RZ/G3E PCIe root-complex driver with split root/child config ops, SoC-specific reset/SYSC/PHY handling, inbound/outbound window programming, INTx+MSI domains, runtime PM, and suspend/resume recovery.
- Important symbols/configuration: `struct rzg3s_pcie_host` holds AXI/PCIe bases, reset groups, SYSC descriptor, IRQ domains, MSI state, per-port refclk/vendor/device IDs, and a raw spinlock for shared hardware access. `struct rzg3s_pcie_soc_data` parameterizes PHY init, reset naming, and SYSC bit locations. Child config cycles are explicit AXI requests via `RZG3S_PCI_REQ*`; root config uses `map_bus` on `host->pcie`.
- Dependencies: PCI host bridge core with separate `ops` and `child_ops`, runtime PM, reset bulk APIs, syscon/regmap, irqdomain/MSI library, DT properties for port IDs and `max-link-speed`.
- Integration role: Probe puts the controller in RC mode via SYSC, deasserts power resets, enables runtime PM clocks, programs DMA/resource windows, initializes IRQ domains, configures hardware/link, then exposes root and child config accessors to PCI core.
- Risks: Child subword config writes use RMW and explicitly warn about possible adjacent RW1C corruption. MSI setup depends on finding a DMA-mapped window inside an already-enabled AXI inbound window; failure there aborts MSI support. Cleanup logic around `config_pre_init`/`config_deinit` is subtle and SoC-dependent. This file contains 2025-era code and newer APIs (`guard`, `scoped_guard`, `field_prep`), so backporting risk is high.
- Study notes: The SoC abstraction is meaningful here; RZ/G3S and RZ/G3E differ substantially in reset and SYSC programming even though the rest of the host logic is shared.

## `sources/bpf-next/drivers/pci/controller/pcie-xilinx-common.h`
- Purpose: Shared interrupt-number definitions for Xilinx PCIe drivers.
- Important symbols/configuration: Enumerates bit positions for link/error/config/INTx/MSI-related interrupts such as `XILINX_PCIE_INTR_LINK_DOWN`, `XILINX_PCIE_INTR_INTX`, `XILINX_PCIE_INTR_MSI`, and various slave/master error causes.
- Dependencies: Linux PCI and ECAM/platform headers only.
- Integration role: Used by controller-specific drivers like `pcie-xilinx-cpm.c` to build masks, domains, and cause tables without duplicating numbers.
- Risks: `XILINX_PCIE_INTR_PM_PME_RCVD` and `XILINX_PCIE_INTR_MSI` both map to bit 17, so meaning is controller-context-dependent and easy to misuse.
- Study notes: This header is tiny but semantically important because the cause indices drive the IRQ-domain mappings and warning strings.

## `sources/bpf-next/drivers/pci/controller/pcie-xilinx-cpm.c`
- Purpose: Xilinx Versal CPM/CPM5 PCIe host driver using generic ECAM config space, CPM-specific interrupt routing, legacy INTx and event IRQ domains, and minor link/bridge enable initialization.
- Important symbols/configuration: `struct xilinx_cpm_variant` captures CPM generation differences (`ir_status`, `ir_enable`, `ir_misc_value`, version enum). `struct xilinx_cpm_pcie` stores both bridge CSR base and CPM SLCR base, two IRQ domains, ECAM window, and shared register lock. IRQ handling is split into legacy INTx (`IDRN/IDRN_MASK`) and RC event interrupts (`IDR/IMR` plus optional SLCR local status).
- Dependencies: PCI ECAM core (`pci_ecam_create`, `pci_generic_ecam_ops`), irqdomain/chained IRQ infrastructure, DT-named resources `cfg`, `cpm_slcr`, and optionally `cpm_csr`.
- Integration role: Probe allocates a host bridge, optionally sets up IRQ domains depending on variant, maps ECAM/config resources, initializes bridge interrupt state, wires chained handlers, and then hands generic ECAM ops to `pci_host_probe()`.
- Risks: Host bridge `sysdata` is the ECAM window (`port->cfg`), not the controller struct, because config accesses are entirely generic; controller-private state only matters for interrupts. CPM5NC host skips all IRQ-domain setup and some init, so support is intentionally asymmetric. Event IRQ handler clears registers in both bridge and CPM SLCR spaces; ordering bugs there would be hard to diagnose.
- Study notes: This driver is much thinner than the MediaTek/Renesas/Rockchip ones because enumeration uses standard ECAM; the interesting part is variant-specific interrupt plumbing rather than config or ATU programming.
