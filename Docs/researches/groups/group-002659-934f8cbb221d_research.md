## `sources/bpf-next/drivers/net/ethernet/sun/cassini.h`
Purpose: this header is the hardware/driver ABI for the Sun Cassini, Cassini+, and Saturn Ethernet MACs. It defines the MMIO register map, bitfields, descriptor formats, header-parser firmware tables, PHY identifiers, driver-private state, and ring sizing/alignment rules used by the actual driver implementation.

Important symbols/configuration:
- Revision/variant IDs: `CAS_ID_REV2`, `CAS_ID_REVPLUS`, `CAS_ID_REVSATURNB2`; many registers are explicitly split into common, Cassini-only (`REG_MINUS_*`), and Cassini+-only (`REG_PLUS_*`) spaces.
- Major register blocks are grouped by function: global/BIM/interrupts, TX DMA (`REG_TX_*`), RX DMA (`REG_RX_*`), header parser (`REG_HP_*`), MAC (`REG_MAC_*`), MIF/PHY management (`REG_MIF_*`), PCS/SERDES (`REG_PCS_*`), and local bus/entropy device.
- Ring and sizing policy is compile-time: `TX_DESC_RING_INDEX`, `RX_DESC_RING_INDEX`, `RX_COMP_RING_INDEX`, derived sizes/macros such as `DESC_RING_I_TO_S`, `COMP_RING_I_TO_S`, `TX_DESC_RING_SIZE`, plus `#error` checks for valid index ranges.
- DMA/descriptor ABI:
  - `struct cas_tx_desc` and `TX_DESC_*` encode buffer length, checksum offload, SOF/EOF, interrupt request, CRC suppression.
  - `struct cas_rx_desc` carries free-buffer `index` plus DMA `buffer`.
  - `struct cas_rx_comp` and `RX_COMP[1-4]_*` define the receive completion format, including packet sizes, header/data offsets, flow/reassembly metadata, checksum, hash, and error flags.
- Header parser firmware is a compact DSL:
  - `cas_hp_inst_t` describes one parser instruction.
  - `OP_*` and `CL_REG`/`LD_*`/`IM_*`/`ST_FLG` define compare and output opcodes.
  - Multiple static firmware tables are conditionally compiled, e.g. `cas_prog_ip46tcp4tab`, `cas_prog_ip46tcp4nohttptab`, `cas_prog_ip4fragtab`, `cas_prog_workaroundtab`, `cas_prog_encryptiontab`; `CAS_HP_FIRMWARE` is selected by preprocessor defaults.
- Driver state:
  - `struct cas` is the core runtime object, holding locks, MMIO base, ring indices, NAPI, DMA blocks, TX/RX buffer ownership, PHY/link state, reset work/timers, PCI characteristics, and firmware metadata.
  - `struct cas_init_block` lays out the DMA-visible RX completion, RX descriptor, TX descriptor, and TX completion-writeback memory in one aligned block.

Dependencies/integration role:
- This header depends on standard Linux kernel networking and PCI types visible in the struct fields: `spinlock_t`, `mutex`, `napi_struct`, `sk_buff`, `page`, `timer_list`, `work_struct`, `pci_dev`, `net_device`, `dma_addr_t`, `__le64`.
- It is the single source of truth for hardware programming constants and in-memory descriptor layout; any `.c` file touching Cassini hardware will consume these macros and structs directly.

Risks:
- Variant confusion is easy: many registers/fields are valid only on Cassini, Cassini+, or Saturn, and some fields have different meanings across variants.
- The code is highly alignment-sensitive: RX desc/comp rings must be 8 KB aligned, TX desc 2 KB aligned, completion writeback 8-byte aligned; changing ring sizes affects `struct cas_init_block`.
- Bitfield helpers are manual masks/shifts; mistakes in `CAS_BASE`, `CAS_VAL`, or descriptor packing would silently corrupt DMA state.
- Reset and enable sequencing is timing-sensitive; comments document required polling/delays around `REG_SW_RESET`, `REG_MAC_TX_CFG`, `REG_MAC_RX_CFG`, and parser/FIFO diagnostic access.
- The header parser firmware tables are compile-time selected and opaque; behavior changes materially with `USE_HP_*`/`*_DEFAULT` defines.

Study notes:
- Read this file as three layers: hardware register map, DMA descriptor ABI, then driver-private software state.
- The header-parser tables are worth isolating separately; they encode packet classification/reassembly policy more like microcode than ordinary C logic.
- Several comments carry operational rules the implementation must honor; they are as important as the bit definitions.

## `sources/bpf-next/drivers/net/ethernet/sun/ldmvsw.c`
Purpose: this is a Sun4v LDOM virtual switch port driver. It exposes each `vsw-port` as a Linux `net_device`, while delegating most transport/data-path behavior to the shared Sun virtual networking helpers in `sunvnet_common.h`.

Important symbols/configuration:
- Module identity: `DRV_MODULE_NAME`, `DRV_MODULE_VERSION`, `version[]`, module metadata.
- Transport/versioning:
  - `vsw_versions[]` lists supported VIO protocol versions in descending preference.
  - `vsw_ldc_cfg` sets LDC mode to `LDC_MODE_UNRELIABLE` with `mtu = 64` and `sunvnet_event_common` as the event handler.
  - `vsw_vio_ops` wires attribute exchange and handshake completion to common helpers.
- Netdev/ethtool surface:
  - `vsw_ethtool_ops` only exposes driver info, debug `msg_enable`, and link state.
  - `vsw_ops` binds open/stop, RX mode, MAC address setting, TX timeout, TX, queue selection, and optional poll controller.
  - `vsw_select_queue()` returns `port->q_index`, so transmit queue mapping is driven by per-port state from the common layer.
- Device instantiation:
  - `vsw_alloc_netdev()` creates a multiqueue Ethernet device with `VNET_MAX_TXQS`, fixed head/tailroom, checksum/scatter-gather features, and MTU range `ETH_MIN_MTU..VNET_MAX_MTU`.
  - Interface names are formatted as `vif<handle>.<port_id>`.
  - The visible MAC address for these interfaces is the static `vsw_port_hwaddr`; the peer MAC is stored separately in `port->raddr`.
- Shared virtual-switch tracking:
  - Global `vnet_list` plus `vnet_list_mutex` group ports by parent switch.
  - `vsw_get_vnet()` walks the machine description, finds the parent `"virtual-network-switch"`, reads `local-mac-address` and `cfg-handle`, and reuses or allocates one `struct vnet` keyed by `local_mac`.
- Probe/remove:
  - `vsw_port_probe()` reads `remote-mac-address` and `id` from machine description, associates the port with a shared `vnet`, allocates/registers the netdev, initializes VIO/LDC/NAPI/timers, inserts the port onto `vp->port_list`, and brings the port up.
  - `vsw_port_remove()` stops timers/NAPI/netdev, removes the port from RCU lists, frees TX buffers/LDC state, and frees the netdev.
  - Module init/exit register and unregister a `vio_driver` matching `.type = "vsw-port"`.

Dependencies/integration role:
- Direct dependencies are Linux networking core, ethtool, timer/NAPI infrastructure, Sun machine-description (`mdesc_*`) APIs, VIO/LDC (`asm/vio.h`, `asm/ldc.h`), and the local shared implementation surface in `sunvnet_common.h`.
- This file is a thin adapter between the VIO subsystem and the shared sunvnet transport logic. It contributes ldmvsw-specific discovery, naming, per-port `net_device` setup, and lifetime management; TX/RX mechanics are intentionally centralized in the common helpers.

Risks:
- `vsw_get_vnet()` groups `struct vnet` objects solely by `local_mac`; if distinct switches could share that value, ports would be coalesced into one shared object.
- Lifetime is split across a global list, RCU port lists, and separate driver unregister/cleanup phases; correctness depends on `vio_unregister_driver()` removing ports before `vsw_cleanup()`.
- The interface MAC is intentionally synthetic (`FE:FF:FF:FF:FF:FF`), while the remote endpoint MAC is kept in `port->raddr`; anyone reading the device address must understand that distinction.
- `sprintf(dev->name, ...)` writes directly into `dev->name`; the resulting format is short here, but it is still a fixed-buffer naming path.
- TSO is forcibly disabled (`port->tso = false`) because the comment says it misbehaves in bridge mode; performance tuning must respect that design choice.

Study notes:
- Start with `vsw_port_probe()`; it shows the full integration path from firmware description to registered `net_device`.
- The file is intentionally small because most behavior is outsourced to `sunvnet_*_common`; the key local logic is topology discovery and object lifetime.
- Pay attention to the distinction between `struct vnet` (shared switch-level object) and `struct vnet_port` (per-netdev/per-port object).
