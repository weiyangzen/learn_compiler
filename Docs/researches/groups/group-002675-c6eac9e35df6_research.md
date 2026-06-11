## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_phy.c`
Purpose: PHY/phylink bring-up and teardown for `txgbe`, including three paths: AML-specific handoff, external copper PHY attach, and SFP/PCS plumbing for non-copper devices.

Important symbols/configuration:
- `txgbe_swnodes_register()` fabricates software nodes for GPIO, DesignWare I2C, SFP, and phylink. GPIO lines 0..5 are hard-mapped to SFP signals.
- `txgbe_pcs_read()/write()` expose the internal XPCS via a Clause 45 `mii_bus` using `TXGBE_XPCS_IDA_ADDR/DATA`.
- `txgbe_phylink_init()` sets `phylink_config`, choosing `PHY_INTERFACE_MODE_XAUI` for copper and `10GBASER` plus SFP-backed firmware node for pluggables.
- `txgbe_mac_link_up()/down()` are the MAC-side link state transitions; they program MAC speed bits, RX/TX enable, pause, PTP cyclecounter reset, and VF link notifications.

Dependencies:
- Linux phylink/phylib/XPCS, software nodes/property API, gpiochip, regmap, clock lookup, platform devices.
- WangXun common library calls such as `wx_fc_enable`, `wx_ping_all_vfs_with_link_status`, `wx_ptp_reset_cyclecounter`, `wx_phy_read_reg_mdi_c45`.

Integration role:
- `txgbe_init_phy()` is the orchestration entrypoint. It chooses the hardware path, then stages software node registration, PCS MDIO, phylink creation, GPIO, clock, I2C, and SFP device registration with ordered unwind.
- `txgbe_link_irq_handler()` bridges device link interrupts into phylink, using PCS change notification when PCS exists, otherwise direct MAC notification.

Risks:
- Cleanup is asymmetric by hardware type; AML and copper-SP paths bypass the SFP/I2C/node teardown path, so future changes must preserve that split.
- `txgbe_mac_config()` is empty, so negotiation-dependent MAC tuning must be handled elsewhere or is currently unsupported here.
- `txgbe_i2c_register()` creates a regmap but does not store it; correctness depends on the DesignWare child locating the parent-mapped register interface indirectly.
- Link IRQ reports only up/down from `TXGBE_CFG_PORT_ST`; richer state changes are not surfaced here.

Study notes:
- Read this with `struct txgbe_nodes` and register macros from `txgbe_type.h`.
- The file is mostly infrastructure glue: software-node topology, bus registration, and phylink lifecycle rather than PHY algorithms.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_phy.h`
Purpose: tiny public interface for the PHY/phylink support implemented in `txgbe_phy.c`.

Important symbols/configuration:
- Exports `txgbe_link_irq_handler()`, `txgbe_init_phy()`, and `txgbe_remove_phy()`.

Dependencies:
- Relies on `struct txgbe` being visible through including translation units.

Integration role:
- Lets the main driver call PHY init/remove and wire the link interrupt handler without exposing internal helpers.

Risks:
- No forward declaration for `struct txgbe` here; successful inclusion depends on include ordering in users.

Study notes:
- This header is intentionally narrow; the real contract details live in `txgbe_type.h` and `txgbe_phy.c`.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbe/txgbe_type.h`
Purpose: central type/register/constants header for the physical-function `txgbe` driver.

Important symbols/configuration:
- Device and subsystem IDs distinguish SP/WX1820/AML variants and interface modes.
- Register map includes PHY/XPCS (`TXGBE_XPCS_IDA_*`), GPIO/I2C blocks, link status, interrupt bits, flow director state, and AML-specific MAC registers.
- ABI-relevant mailbox/firmware message structs include `txgbe_hic_get_module_info`, `txgbe_hic_ephy_setlink`, `txgbe_hic_ephy_getlink`, and `txgbe_hic_i2c_read`.
- `struct txgbe_nodes` models the software-node/property layout used for GPIO/I2C/SFP/phylink registration.
- `struct txgbe` extends the shared `wx` core with PHY/PCS, GPIO/I2C/SFP, clock lookup, IRQ metadata, flow director state, and link advertisement masks.

Dependencies:
- Linux property, IRQ, PHY, ethtool link-mode macros, and shared WangXun `wx_type.h`.

Integration role:
- Supplies the constants and structs consumed by PHY code, mailbox code, flow director, and likely the broader PF driver.
- `NODE_PROP` and `enum txgbe_swnodes` directly shape the software-node construction in `txgbe_phy.c`.

Risks:
- This file mixes hardware register layout, wire/message structs, feature flags, and driver-private state; changes here have wide blast radius.
- Firmware/mailbox structs are layout-sensitive and must stay packed-by-convention-compatible with device firmware expectations.

Study notes:
- The most relevant pieces for this subset are the XPCS/I2C/GPIO register definitions and the `struct txgbe`/`struct txgbe_nodes` layout that `txgbe_phy.c` consumes.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbevf/Makefile`
Purpose: build rule for the WangXun virtual-function driver.

Important symbols/configuration:
- `obj-$(CONFIG_TXGBE) += txgbevf.o`
- `txgbevf-objs := txgbevf_main.o`

Dependencies:
- Tied to the same `CONFIG_TXGBE` Kconfig symbol as the PF family, at least in this visible subset.

Integration role:
- Builds the VF as a single-object module from `txgbevf_main.c`.

Risks:
- VF enablement being keyed off `CONFIG_TXGBE` rather than a visible dedicated VF symbol couples PF/VF build selection.

Study notes:
- Minimal wrapper; most behavior is inherited from shared `libwx` code.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbevf/txgbevf_main.c`
Purpose: PCI probe/remove and software initialization for the WangXun VF driver.

Important symbols/configuration:
- `txgbevf_pci_tbl` enumerates supported VF device IDs across SP/WX1820/AML families.
- `txgbevf_netdev_ops` delegates most behavior to shared VF helpers: `wxvf_open`, `wxvf_close`, `wx_xmit_frame`, `wx_set_mac_vf`.
- `txgbevf_set_num_queues()` asks the PF over mailbox for traffic-class/queue config, then derives RSS queue counts with API-version gating.
- `txgbevf_sw_init()` performs shared `wx` init, mailbox init, hardware reset/init, API negotiation, MAC-address setup, queue/ring defaults, and feature flags.

Dependencies:
- Heavy reliance on `libwx`: mailbox, VF reset/init, interrupt scheme, service task/timer, ethtool ops, firmware version query.
- PCI core, netdev APIs, DMA mapping APIs.

Integration role:
- Acts as the VF-specific thin layer over a generic `wx` VF framework.
- `txgbevf_probe()` allocates a `struct wx`-backed netdev, maps BAR0 and BAR4, runs VF init, enables interrupts/service work, and registers the netdev.

Risks:
- Error unwinds free raw allocations from shared init (`vfinfo`, `rss_key`, `mac_table`) manually; future ownership changes in `libwx` could break this path.
- Queue count logic depends on PF mailbox response and `vf_api >= wx_mbox_api_13`; older API behavior silently caps queue usage.
- `eth_hw_addr_set(netdev, wx->mac.perm_addr); ether_addr_copy(netdev->perm_addr, wx->mac.addr);` is slightly non-obvious and worth rechecking when touching MAC initialization.

Study notes:
- This file is mostly integration glue; deeper VF behavior is in the shared `wxvf_*` and `wx_*` helpers not shown here.

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbevf/txgbevf_type.h`
Purpose: VF-local constants for device IDs, queue/vector limits, and default ring/work sizes.

Important symbols/configuration:
- VF PCI IDs for SP/WX1820/AML variants.
- Hard caps: `TXGBEVF_MAX_MSIX_VECTORS = 2`, RSS/queue counts limited to 4, ring defaults `128`.

Dependencies:
- Consumed by `txgbevf_main.c`.

Integration role:
- Supplies the VF-specific sizing policy layered on top of shared `wx` VF infrastructure.

Risks:
- Very small queue/vector limits mean scaling behavior is intentionally constrained; any PF/VF negotiation changes must stay within these constants.

Study notes:
- This header is the VF counterpart to the much larger PF `txgbe_type.h`, but intentionally much narrower.

## `sources/bpf-next/drivers/net/ethernet/wiznet/Kconfig`
Purpose: Kconfig menu for WIZnet Ethernet drivers and bus-mode selection.

Important symbols/configuration:
- Vendor gate `NET_VENDOR_WIZNET`.
- Driver symbols: `WIZNET_W5100`, `WIZNET_W5300`, `WIZNET_W5100_SPI`.
- Choice block controls `WIZNET_BUS_DIRECT`, `WIZNET_BUS_INDIRECT`, or runtime-selected `WIZNET_BUS_ANY`.

Dependencies:
- `HAS_IOMEM` for MMIO parts, `SPI` for the SPI transport driver.

Integration role:
- Compile-time selection influences low-level access model in `w5100.c`/`w5300.c`; `CONFIG_WIZNET_BUS_*` directly changes code paths.

Risks:
- The bus-mode choice affects generated code, not just runtime defaults. Driver behavior and required MMIO resource size differ materially between choices.

Study notes:
- `WIZNET_W5100_SPI` depends on both `WIZNET_BUS_ANY` and `WIZNET_W5100`, reflecting that SPI is treated as a runtime-selected transport variant under the W5100 family umbrella.

## `sources/bpf-next/drivers/net/ethernet/wiznet/Makefile`
Purpose: build wiring for WIZnet drivers.

Important symbols/configuration:
- Builds `w5100.o`, `w5100-spi.o`, and `w5300.o` under their corresponding Kconfig symbols.

Dependencies:
- Mirrors the Kconfig symbols in the same directory.

Integration role:
- Separates common W5100 core logic (`w5100.o`) from its SPI frontend (`w5100-spi.o`).

Risks:
- None beyond the expected symbol-to-object coupling.

Study notes:
- `w5100-spi.o` depends on exported symbols from `w5100.o`, so build/link ordering through Kbuild matters.

## `sources/bpf-next/drivers/net/ethernet/wiznet/w5100-spi.c`
Purpose: SPI transport frontend for the shared W5100/W5200/W5500 Ethernet core.

Important symbols/configuration:
- Defines opcode/layout variants for each chip family: `W5100_SPI_*`, `W5200_SPI_WRITE_OPCODE`, `W5500_SPI_*_CONTROL`.
- Provides per-chip `struct w5100_ops` tables with byte/16-bit/bulk read-write callbacks and optional `init`.
- `w5200_spi_priv` and `w5500_spi_priv` serialize access to cacheline-aligned command buffers for DMA-safe SPI transfers.
- `w5100_spi_probe()` selects ops from OF/SPI match data and calls common `w5100_probe()` with optional per-chip private storage.

Dependencies:
- SPI core, device tree match data, shared `w5100.h` core contract.

Integration role:
- Converts SPI framing differences into the generic `w5100_ops` interface consumed by the common datapath in `w5100.c`.

Risks:
- W5100 byte/bulk access loops use many single-byte SPI transactions, which is simple but potentially slow.
- Shared command buffers require the mutex discipline to remain correct; removing it would race multi-transfer bulk ops.
- `w5100_spi_probe()` passes `-EINVAL` as `link_gpio`, meaning link state falls back to “always up” semantics in the core unless another transport provides GPIO support.

Study notes:
- The core pattern is “transport-specific ops + shared MACRAW datapath.” Compare these ops against the MMIO ops in `w5100.c`.

## `sources/bpf-next/drivers/net/ethernet/wiznet/w5100.c`
Purpose: common Ethernet/MACRAW driver core for W5100/W5200/W5500 families, covering MMIO transports and shared datapath/lifecycle logic.

Important symbols/configuration:
- `struct w5100_priv` carries chip layout offsets, IRQs, NAPI/workqueue state, promiscuous mode, and transport ops.
- Two MMIO access modes are implemented: direct mapped access and indirect address/data access; compile-time `CONFIG_WIZNET_BUS_*` can hardwire these or defer to runtime `priv->ops`.
- Ring-buffer helpers `w5100_readbuf()`/`writebuf()` handle wraparound in chip RX/TX memory.
- Core lifecycle is `w5100_probe()` -> optional `ops->init()` -> `w5100_hw_reset()` -> IRQ setup -> netdev registration; `w5100_remove()` reverses it.
- TX/RX paths are simple: one outstanding TX queue, socket-0 MACRAW mode, interrupt-driven receive with either NAPI or workqueue depending on `ops->may_sleep`.

Dependencies:
- Platform devices for MMIO transport, SPI frontend via exported `w5100_probe()`/`remove()`, GPIO for optional link detection, standard netdev/ethtool APIs.

Integration role:
- Serves both as the platform/MMIO driver and as a reusable core exported to `w5100-spi.c`.
- Abstracts chip differences through `struct w5100_ops` plus per-chip memory/register layout chosen in `w5100_probe()`.

Risks:
- `w5100_command()` busy-waits until command clear with a fixed timeout; hardware stalls become synchronous failures.
- RX alloc failure advances/discards the whole pending receive region, dropping packets to recover.
- Workqueue vs NAPI split depends on `may_sleep`; transport authors must set this correctly or may sleep in IRQ-context-adjacent paths.
- `register_netdev()` happens before transport init/reset in `w5100_probe()`, so userspace may observe a registered device before low-level setup fully succeeds if later stages fail and unwind.

Study notes:
- The chip is used only in MACRAW socket mode; the on-chip TCP/IP stack is intentionally ignored.
- The exported `w5100_ops_priv()` alignment helper is the bridge for transport-private storage placed behind `struct w5100_priv`.

## `sources/bpf-next/drivers/net/ethernet/wiznet/w5100.h`
Purpose: shared public contract between the W5100 core and transport frontends.

Important symbols/configuration:
- Chip IDs `W5100`, `W5200`, `W5500`.
- `struct w5100_ops` defines the transport ABI: scalar and bulk register access, optional reset/init, and `may_sleep`.
- Exports `w5100_ops_priv()`, `w5100_probe()`, `w5100_remove()`, and `w5100_pm_ops`.

Dependencies:
- Assumes `struct net_device` and `struct device` visibility from includers.

Integration role:
- Lets SPI and MMIO frontends plug into a single common datapath implementation.

Risks:
- `struct w5100_ops` is performance- and context-sensitive; incorrect `may_sleep` or broken bulk semantics would corrupt shared core assumptions.

Study notes:
- This is the key abstraction boundary in the WIZnet W5100 family code.

## `sources/bpf-next/drivers/net/ethernet/wiznet/w5300.c`
Purpose: standalone platform/MMIO driver for the WIZnet W5300, using 16-bit register/FIFO access rather than the shared W5100 transport abstraction.

Important symbols/configuration:
- `struct w5300_priv` tracks direct vs indirect access mode, IRQ/link GPIO, NAPI, and netdev state.
- Access mode is selected from resource size: direct MMIO if large enough, otherwise indirect address/data register mode.
- `w5300_hw_reset()` initializes MAC address, disables IRQs, configures RX/TX memory as 64K each, and programs memory type.
- TX/RX paths use FIFOs directly: `w5300_write_frame()` and `w5300_read_frame()`, with NAPI-driven receive.
- `w5300_hw_probe()` validates chip ID via `W5300_IDR` and requests the main IRQ plus optional GPIO-based link IRQ.

Dependencies:
- Platform devices/resources, optional `wiznet_platform_data`, GPIO, netdev/NAPI/ethtool.

Integration role:
- Provides the non-SPI W5300 driver selected by `CONFIG_WIZNET_W5300`.
- Shares overall design ideas with `w5100.c` but not code.

Risks:
- `w5300_read_frame()` and `w5300_write_frame()` assume even-word FIFO semantics; odd-length handling relies on chip behavior around trailing reads/writes.
- `w5300_resume()` uses `if (!netif_running(ndev))`, which is unusual versus the suspend path and may merit scrutiny when debugging PM.
- As with W5100, receive buffer allocation failure drops queued data to recover.

Study notes:
- Unlike the W5100 family, W5300 is not funneled through a reusable transport-ops layer; the datapath is self-contained here.

## `sources/bpf-next/drivers/net/ethernet/xilinx/Kconfig`
Purpose: Kconfig menu for Xilinx Ethernet drivers.

Important symbols/configuration:
- Vendor gate `NET_VENDOR_XILINX`.
- Drivers: `XILINX_EMACLITE`, `XILINX_AXI_EMAC`, `XILINX_LL_TEMAC`.
- `XILINX_AXI_EMAC` selects `PHYLINK` and `DIMLIB`; `LL_TEMAC` selects `PHYLIB`.

Dependencies:
- Mostly `HAS_IOMEM`; AXI Ethernet additionally depends on `XILINX_DMA`.

Integration role:
- Encodes which networking core each driver builds against: phylib for TEMAC, phylink for AXI Ethernet.

Risks:
- Feature selection differs materially by driver family; shared user expectations across Xilinx NICs would be wrong.

Study notes:
- This subset includes full LL TEMAC code and only the AXI Ethernet header, so the `PHYLINK` selection aligns with visible header design.

## `sources/bpf-next/drivers/net/ethernet/xilinx/Makefile`
Purpose: build rules for Xilinx Ethernet drivers.

Important symbols/configuration:
- `ll_temac` is built from `ll_temac_main.o` and `ll_temac_mdio.o`.
- `xilinx_emac` is built from `xilinx_axienet_main.o` and `xilinx_axienet_mdio.o`.
- `xilinx_emaclite.o` is standalone.

Dependencies:
- Mirrors Kconfig symbols.

Integration role:
- Shows LL TEMAC and AXI Ethernet are split into main datapath and MDIO support objects.

Risks:
- The comment says “Xilink”, but that is cosmetic only.

Study notes:
- Useful for understanding module boundaries before diving into headers/source.

## `sources/bpf-next/drivers/net/ethernet/xilinx/ll_temac.h`
Purpose: main register/descriptor/type header for the Xilinx LL TEMAC + LocalLink DMA driver.

Important symbols/configuration:
- Option bits `XTE_OPTION_*` define MAC behavior toggles and defaults.
- Large register map covers DMA channels, direct TEMAC registers, indirect TEMAC registers, MII management, and descriptor status bits.
- `struct cdmac_bd` describes the DMA descriptor ABI, including app fields used for completion, checksum, and pointer storage.
- `struct temac_local` holds MAC/PHY state, register access callbacks, DMA ring state, IRQ coalescing settings, and restart work.

Dependencies:
- Netdev, OF/platform, optional PPC DCR accessors, PHY interfaces.

Integration role:
- Shared contract between `ll_temac_main.c` and `ll_temac_mdio.c`.
- Encodes both hardware register layout and driver-private state.

Risks:
- Descriptor fields like `app0..app4` have hardware-defined semantics; any repurposing must preserve DMA expectations.
- `indirect_lock` is explicitly shared across interfaces in one TEMAC block, so lock ownership is cross-device, not purely private.

Study notes:
- The most critical study areas are the indirect register access model and DMA descriptor status/control bits.

## `sources/bpf-next/drivers/net/ethernet/xilinx/ll_temac_main.c`
Purpose: full LL TEMAC MAC + LocalLink DMA driver, including register access, DMA ring management, PHY hookup, interrupts, sysfs, and ethtool control.

Important symbols/configuration:
- Indirect access helpers `temac_indirect_*` serialize TEMAC/MDIO register operations and poll `XTE_RDY0_HARD_ACS_RDY_MASK`.
- DMA access can be DCR-based or memory-mapped, with endianness-specific register accessors for both TEMAC and DMA blocks.
- `temac_dma_bd_init()` allocates coherent TX/RX descriptor rings and RX skbs, configures IRQ coalescing, and primes DMA tail/current pointers.
- `temac_device_reset()` resets RX/TX MAC blocks, DMA, descriptor rings, default options, MAC address, and multicast filter state.
- TX path `temac_start_xmit()` supports fragmented skb DMA and optional partial checksum offload through descriptor app fields.
- RX path `ll_temac_recv()` consumes completed descriptors, reconstructs skbs, handles optional RX checksum completion, replenishes RX buffers, and works around DMA stalling when buffers run low via delayed restart work.

Dependencies:
- PHYLIB/OF PHY, DMA mapping APIs, device tree/platform data, sysfs, netdev/ethtool APIs, optional PPC DCR infrastructure.

Integration role:
- Main LL TEMAC platform driver; pairs with `ll_temac_mdio.c` for MDIO registration and uses `temac_local` defined in the header.
- Bridges Xilinx TEMAC MAC registers with a LocalLink DMA engine rather than a generic DMA framework.

Risks:
- Indirect access timeout paths use `WARN_ON` and may continue after failed waits, which can leave register sequencing inconsistent.
- RX replenishment can temporarily run with unallocated descriptors; the delayed restart work is a mitigation for DMA halting on exhausted buffers.
- TX fragment mapping unwind is nontrivial and pointer/index sensitive; this is a high-risk area for regressions.
- Promiscuous/multicast programming writes a very small CAM (`MULTICAST_CAM_TABLE_NUM = 4`) before falling back to promiscuous mode.

Study notes:
- Read together with `ll_temac.h`; the driver is descriptor-centric and lock-sensitive.
- The most distinctive design points are shared indirect-register locking and the explicit DMA halt/restart handling when RX descriptors run dry.

## `sources/bpf-next/drivers/net/ethernet/xilinx/ll_temac_mdio.c`
Purpose: MDIO bus implementation layered on LL TEMAC’s indirect register access mechanism.

Important symbols/configuration:
- `temac_mdio_read()` writes `(phy_id << 5) | reg` into `XTE_LSW0_OFFSET`, then triggers/reads through `XTE_MIIMAI_OFFSET`.
- `temac_mdio_write()` writes data to `XTE_MGTDR_OFFSET`, then the address to `XTE_MIIMAI_OFFSET`.
- `temac_mdio_setup()` computes the MDIO clock divisor from `clock-frequency` or platform data, enables MDIO via `XTE_MC_OFFSET`, allocates a `mii_bus`, and registers it with `of_mdiobus_register()`.

Dependencies:
- Shared `temac_local`, indirect-lock discipline from `ll_temac.h`, PHYLIB, OF/platform data.

Integration role:
- Supplies the `mii_bus` used by `ll_temac_main.c` to connect to a PHY via DT `phy-handle` or platform data.

Risks:
- Clock divisor computation clamps aggressively but assumes the input is the bus clock; bad platform data directly affects MDIO timing.
- Bus registration uses `of_mdiobus_register(bus, np)` with the TEMAC node, so DT layout must be consistent with PHY child expectations.

Study notes:
- This file is small but central: all PHY control for LL TEMAC flows through these indirect MDIO accesses.

## `sources/bpf-next/drivers/net/ethernet/xilinx/xilinx_axienet.h`
Purpose: shared register/constants/type header for the Xilinx AXI Ethernet driver family.

Important symbols/configuration:
- Defines frame-size constants, MAC option bits, AXI DMA register/descriptor layout, Ethernet MAC register map, MDIO control bits, PCS/PHY mode constants, feature flags, and statistics counter indexes.
- `struct axidma_bd` is the DMA descriptor ABI, including 64-bit address extensions and a trailing `struct sk_buff *skb` software field.
- `struct axienet_local` is the main driver-private state: phylink/PCS, clocks, MDIO bus, registers, RX/TX NAPI and DMA rings, DIM state, statistics synchronization, DMA-error work, and optional dmaengine integration.
- Inline helpers `axienet_ior/iow`, DMA register writes, and MDIO lock wrappers define the low-level access contract.

Dependencies:
- DIM library, phylink, clocks, netdev, DMA, VLAN, IRQ APIs.

Integration role:
- Establishes the contract used by the unseen AXI Ethernet source files, especially around phylink, DMA descriptor handling, stats maintenance, and MDIO teardown/setup.

Risks:
- This header mixes hardware ABI, feature detection, and a very large mutable driver state struct; edits require strong awareness of all call sites.
- Statistics state (`hw_stat_base`, `hw_last_counter`, `hw_stats_seqcount`, `reset_in_progress`) suggests concurrency-sensitive rollover handling; consumers must follow the locking model exactly.
- The descriptor format supports both legacy and newer 64-bit-capable DMA IP; address programming helpers depend on `XAE_FEATURE_DMA_64BIT` being accurate.

Study notes:
- For this subset, the key takeaway is architectural: AXI Ethernet is phylink-based, DMA-descriptor-driven, and more feature-rich than LL TEMAC, with built-in support for stats accounting, DIM, PCS handling, and optional dmaengine use.
