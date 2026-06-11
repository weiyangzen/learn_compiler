## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_vcap.c`
- Purpose: Implements Ocelot VCAP TCAM programming for ingress/egress ACL blocks (`VCAP_IS1`, `VCAP_IS2`, `VCAP_ES0`), including entry packing, action packing, counter access, rule ordering, and policer/mirror auxiliary resource management.
- Important symbols/configuration: `struct vcap_data` is the software cache for key/mask/action/counter words; `vcap_cmd()` and `vcap_row_cmd()` drive hardware cache <-> TCAM transfers; `vcap_data_offset_get()` computes per-subword offsets based on type-group granularity; `is1_entry_set()`, `is2_entry_set()`, `es0_entry_set()` encode filter structs into block-specific layouts; `ocelot_vcap_filter_add/del/replace/stats_update()` manage ordered rule lists and hardware relocation.
- Dependencies: Relies on `struct vcap_props` metadata from SoC tables, register access helpers like `ocelot_target_{read,write,_rix}`, policer helpers from `ocelot_police.h`, mirror helpers, kernel list/refcount APIs, and protocol/key enums from `<soc/mscc/ocelot_vcap.h>`.
- Integration role: This is the core translation layer between higher-level flower/offload filters and actual switch ACL hardware. `ocelot_vcap_init()` also discovers hardware VCAP geometry at runtime and initializes all blocks.
- Risks: Bit packing is manual and hardware-specific; `GENMASK(width, 0)` in action type encode/decode looks easy to off-by-one if `width` is “bit count” rather than max bit index; IPv6 matching is partial/repacked into IPv4-shaped storage for IS2; delete/add operations rewrite neighboring entries, so counter preservation depends on `vcap_entry_get()`/`vcap_entry_set()` sequencing.
- Study notes: Follow the path `filter -> block list order -> index -> row read/modify/write`. The comments in `ocelot_vcap_detect_constants()` explain the crucial distinction between TCAM row layout and cache register layout.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_vcap.h`
- Purpose: Public local header for the Ocelot VCAP subsystem.
- Important symbols/configuration: Exposes `OCELOT_POLICER_DISCARD`, `ocelot_vcap_filter_stats_update()`, `ocelot_vcap_init()`, and `ocelot_setup_tc_cls_flower()`.
- Dependencies: Pulls in `ocelot.h`, SoC VCAP definitions, and `flow_offload.h`.
- Integration role: Small bridge header between generic Ocelot driver code and the VCAP implementation.
- Risks: Minimal; API surface is intentionally narrow.
- Study notes: The interesting behavior lives in `ocelot_vcap.c`; this header mostly marks what other driver units are expected to call.

## `sources/bpf-next/drivers/net/ethernet/mscc/ocelot_vsc7514.c`
- Purpose: Platform driver for the VSC7514/Ocelot switch SoC, handling probe/remove, register target mapping, IRQ setup, per-port creation, devlink/PTP/FDMA integration, and overall chip bring-up.
- Important symbols/configuration: `ocelot_chip_init()` selects `vsc7514_regmap` and regfields; `mscc_ocelot_probe()` maps hardware targets (`SYS`, `REW`, `QSYS`, `ANA`, `QS`, `S0..S2`, optional `PTP`/`FDMA`), sets `vsc7514_vcap_props`, VCAP policer range, and calls `ocelot_init()`; interrupt handlers are `ocelot_xtr_irq_handler()` and `ocelot_ptp_rdy_irq_handler()`.
- Dependencies: Uses devlink, phylink/DSA-side Ocelot helpers, OF resource discovery, regmap/syscon, optional FDMA/PTP subsystems, and exported register tables from `vsc7514_regs.c`.
- Integration role: Top-level hardware instantiation point for the Microsemi switch driver on this chip family.
- Risks: Probe ordering matters: targets and HSIO must exist before `ocelot_init()`, and ports/devlink teardown paths must stay symmetrical. Port count is derived from DT child count, so DT correctness is critical.
- Study notes: Read this alongside `vsc7514_regs.c` and common `ocelot` core code; this file is mostly orchestration, not datapath logic.

## `sources/bpf-next/drivers/net/ethernet/mscc/vsc7514_regs.c`
- Purpose: Defines VSC7514 register field descriptors, per-target register maps, and VCAP field/property metadata used by the Ocelot core.
- Important symbols/configuration: `vsc7514_regfields[]` maps symbolic regfields to bit positions; `vsc7514_regmap[]` binds hardware targets to address tables; `vsc7514_vcap_{es0,is1,is2}_{keys,actions}` describe bit offsets/widths for filter/action fields; `vsc7514_vcap_props[]` provides per-block action type widths, action table shapes, target IDs, and field tables.
- Dependencies: Consumed by `ocelot_vsc7514.c` and `ocelot_vcap.c`; depends on SoC register/VCAP enums from `<soc/mscc/...>`.
- Integration role: This is the ABI description of the chip for the driver: register topology plus TCAM field layout.
- Risks: Any field offset mismatch corrupts hardware programming silently. Comments already note at least one manual/documentation discrepancy in IS1 action shifts.
- Study notes: For VCAP debugging, this file is the authoritative bit layout reference. Pair field offsets here with `vcap_key_set()`/`vcap_action_set()` callsites in `ocelot_vcap.c`.

## `sources/bpf-next/drivers/net/ethernet/mucse/Kconfig`
- Purpose: Adds the Mucse vendor menu and the `MGBE` driver option.
- Important symbols/configuration: `NET_VENDOR_MUCSE` gates the subtree; `MGBE` is a tristate PCI dependency producing module `rnpgbe`.
- Dependencies: Standard Kconfig PCI dependency only.
- Integration role: Build-time entry point for the Mucse 1GbE driver family.
- Risks: None in code terms; documentation path still references `rnpgbe.rst`, so feature expectations depend on external docs not shown here.
- Study notes: Useful to confirm the driver is intentionally narrow: one vendor subtree, one adapter family.

## `sources/bpf-next/drivers/net/ethernet/mucse/Makefile`
- Purpose: Hooks the Mucse vendor subtree into kernel build output.
- Important symbols/configuration: `obj-$(CONFIG_MGBE) += rnpgbe/`.
- Dependencies: Controlled entirely by `CONFIG_MGBE`.
- Integration role: Delegates actual object construction to the `rnpgbe` subdirectory.
- Risks: None.
- Study notes: Confirms there is only one compiled driver under this vendor tree in the provided subset.

## `sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/Makefile`
- Purpose: Defines the rnpgbe module composition.
- Important symbols/configuration: Builds `rnpgbe.o` from `rnpgbe_main.o`, `rnpgbe_chip.o`, `rnpgbe_mbx.o`, `rnpgbe_mbx_fw.o`.
- Dependencies: `CONFIG_MGBE`.
- Integration role: Shows driver split: PCI/netdev lifecycle, chip init, mailbox transport, and firmware protocol.
- Risks: No feature stubs beyond these four units, so missing functionality likely means driver is intentionally minimal at this stage.
- Study notes: The split is clean and helpful for reading order: header -> hw/chip -> mailbox transport -> mailbox commands -> main.

## `sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe.h`
- Purpose: Shared private definitions for the Mucse rnpgbe driver.
- Important symbols/configuration: Board enum (`board_n500`, `board_n210`), mailbox state in `struct mucse_mbx_info`, device state in `struct mucse_hw` and `struct mucse`, device IDs, and `mucse_hw_wr32()` MMIO write helper.
- Dependencies: Linux PCI/netdev/mutex types; used across all rnpgbe source files.
- Integration role: Central driver-private ABI.
- Risks: `struct mucse_stats` currently tracks only `tx_dropped`, matching the very minimal datapath in `rnpgbe_main.c`; future growth will likely need fuller stats and locking rules.
- Study notes: The mailbox fields (`fwpf_*`, `pf2fw_mbx_ctrl`, counters) explain most of the subsequent transport code.

## `sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_chip.c`
- Purpose: Board-family-specific hardware initialization and thin wrappers around firmware mailbox operations.
- Important symbols/configuration: `rnpgbe_get_permanent_mac()`, `rnpgbe_reset_hw()`, `rnpgbe_send_notify()`, and `rnpgbe_init_hw()`; board-specific mailbox base selection in `rnpgbe_init_n500()` and `rnpgbe_init_n210()`.
- Dependencies: Mailbox command layer (`rnpgbe_mbx*`), hardware constants from `rnpgbe_hw.h`, and core ether helpers.
- Integration role: Converts generic board type into register bases and firmware mailbox parameters before the main PCI probe proceeds.
- Risks: `hw->port` is hard-coded to `0`, so multi-port distinctions appear unimplemented here; all real initialization depends on firmware cooperation.
- Study notes: This file is intentionally small; most behavior is delegated to firmware rather than programmed directly.

## `sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_hw.h`
- Purpose: Holds fixed register and mailbox base offsets plus small hardware constants.
- Important symbols/configuration: Per-board mailbox base addresses, mailbox control/mask offsets, `RNPGBE_DMA_AXI_EN`, and `RNPGBE_MAX_QUEUES`.
- Dependencies: Included by chip/main code.
- Integration role: Constant table for rnpgbe hardware/firmware interface.
- Risks: No comments on register semantics beyond names; correctness depends on these offsets matching firmware/hardware revisions.
- Study notes: This header is the map that `rnpgbe_init_hw()` uses to populate `mucse_mbx_info`.

## `sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_main.c`
- Purpose: PCI probe/remove/shutdown and netdev lifecycle for rnpgbe.
- Important symbols/configuration: PCI ID table maps devices to `board_*`; `rnpgbe_add_adapter()` allocates an Ethernet device, maps BAR2, initializes mailbox/hardware, performs a powerup notify, syncs firmware, resets hardware, fetches MAC, and registers the netdev; `rnpgbe_xmit_frame()` currently drops all TX packets and increments `tx_dropped`.
- Dependencies: PCI core, mailbox firmware sync (`mucse_mbx_sync_fw`), chip helpers, and standard netdev registration.
- Integration role: Entry point from PCI bus into this driver family. It currently establishes a control-plane-only skeleton more than a full data path.
- Risks: `ndo_open`/`ndo_stop` are no-ops; transmit path frees every skb; there is no RX/NAPI/interrupt handling. Resource handling mixes `devm_ioremap()` with manual `free_netdev()`/PCI cleanup, which is okay but emphasizes that only some resources are device-managed.
- Study notes: The comments around power-up then sync are useful: firmware may start in low-power mode, so the mailbox handshake is staged.

## `sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_mbx.c`
- Purpose: Implements low-level PF<->firmware mailbox transport over shared memory/control registers.
- Important symbols/configuration: Base-relative accessors `mbx_data_{rd,wr}32()` and `mbx_ctrl_{rd,wr}32()`; lock acquisition via `mucse_obtain_mbx_lock_pf()` polling `MUCSE_MBX_PFU`; sequence-counter handling with `mucse_mbx_get_fwreq/fwack`, `mucse_mbx_inc_pf_req/pf_ack`; transport API `mucse_write_and_wait_ack_mbx()` and `mucse_poll_and_read_mbx()`.
- Dependencies: `rnpgbe_mbx.h`, mailbox layout initialized in `mucse_mbx_info`, Linux polling helpers and bitfield macros.
- Integration role: Sits beneath the firmware command layer; all higher-level commands serialize through this transport.
- Risks: Correctness depends on sequence counters never spuriously returning zero except reset; comments note reset makes counters zero and is treated as error. The file claims some paths may run in IRQ context and uses atomic polling for lock acquisition accordingly.
- Study notes: The mailbox uses two domains: control registers for ownership/request bits and shared memory for counters/payload. Follow reset -> write req -> wait ack -> wait reply.

## `sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_mbx.h`
- Purpose: Mailbox transport definitions and prototypes.
- Important symbols/configuration: Counter offsets (`MUCSE_MBX_FW2PF_CNT`, `MUCSE_MBX_PF2FW_CNT`, `MUCSE_MBX_FWPF_SHM`), derived control-register macros, and ownership/request bits `MUCSE_MBX_REQ`/`MUCSE_MBX_PFU`.
- Dependencies: Includes `rnpgbe.h`.
- Integration role: Shared ABI between mailbox transport and firmware-command layers.
- Risks: Minimal; semantic meaning lives in `rnpgbe_mbx.c`.
- Study notes: The macro indirection (`MUCSE_MBX_PF2FW_CTRL(mbx)`) makes board-specific offsets flow from `mucse_mbx_info`.

## `sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_mbx_fw.c`
- Purpose: Implements concrete firmware mailbox commands on top of the low-level transport.
- Important symbols/configuration: `mucse_fw_send_cmd_wait_resp()` is the central request/reply helper with mutex serialization and opcode retry matching; commands implemented are sync (`mucse_mbx_sync_fw()` via `GET_HW_INFO`), power state notify (`POWER_UP`), reset (`RESET_HW`), and MAC retrieval (`GET_MAC_ADDRESS`).
- Dependencies: Mailbox transport, protocol structs/enums from `rnpgbe_mbx_fw.h`, and the shared mailbox mutex in `hw->mbx.lock`.
- Integration role: Firmware RPC layer used by probe and chip helpers.
- Risks: Reply matching is opcode-based with a fixed retry count of 3 and no richer correlation fields; if unexpected async replies exist, behavior may be fragile. `mucse_mbx_powerup()` is intentionally fire-and-ack only, unlike other full request/response commands.
- Study notes: The split between transport ACK and command reply is important: ACK only means firmware received the request, not that the command result is available.

## `sources/bpf-next/drivers/net/ethernet/mucse/rnpgbe/rnpgbe_mbx_fw.h`
- Purpose: Defines the firmware command protocol structures and opcodes used by rnpgbe.
- Important symbols/configuration: `enum MUCSE_FW_CMD`, `MUCSE_MBX_REQ_HDR_LEN`, `struct mucse_hw_info`, `struct mbx_fw_cmd_req`, and `struct mbx_fw_cmd_reply`.
- Dependencies: Used by `rnpgbe_mbx_fw.c`.
- Integration role: Wire-format ABI between host driver and Mucse firmware.
- Risks: Packed structures and little-endian fields require exact layout compatibility. The fixed payload unions are small and version evolution would need care.
- Study notes: `reply.mac_addr.addrs[4]` and `reply.hw_info` show the protocol is already multi-port/multi-function aware even though the driver currently uses port 0.

## `sources/bpf-next/drivers/net/ethernet/myricom/Kconfig`
- Purpose: Adds the Myricom vendor menu and Myri-10G driver options.
- Important symbols/configuration: `MYRI10GE` tristate depends on `PCI && INET`, selects `FW_LOADER` and `CRC32`; optional `MYRI10GE_DCA` enables Direct Cache Access support when DCA is available.
- Dependencies: PCI/INET and optionally DCA.
- Integration role: Build-time control for the Myri-10G driver and its optional DCA path.
- Risks: DCA is constrained with `!(MYRI10GE=y && DCA=m)` to avoid illegal built-in/module combinations.
- Study notes: The selected `FW_LOADER` matches the heavy firmware-loading logic in `myri10ge.c`.

## `sources/bpf-next/drivers/net/ethernet/myricom/Makefile`
- Purpose: Hooks the Myricom subtree into the kernel build.
- Important symbols/configuration: `obj-$(CONFIG_MYRI10GE) += myri10ge/`.
- Dependencies: `CONFIG_MYRI10GE`.
- Integration role: Delegates real build work to the `myri10ge` subdirectory.
- Risks: None.
- Study notes: Single-driver vendor subtree in this subset.

## `sources/bpf-next/drivers/net/ethernet/myricom/myri10ge/Makefile`
- Purpose: Builds the Myri-10G driver as one translation unit.
- Important symbols/configuration: `obj-$(CONFIG_MYRI10GE) += myri10ge.o`.
- Dependencies: `CONFIG_MYRI10GE`.
- Integration role: Confirms almost all implementation is concentrated in `myri10ge.c`.
- Risks: Monolithic file increases review complexity.
- Study notes: Supporting headers (`myri10ge_mcp*.h`) define firmware ABI, but the logic stays in one source file.

## `sources/bpf-next/drivers/net/ethernet/myricom/myri10ge/myri10ge.c`
- Purpose: Full PCI Ethernet driver for Myri-10G cards, covering firmware selection/loading/adoption, command transport, queue/ring allocation, IRQ/NAPI handling, TX/RX datapath, ethtool, watchdog-based recovery, multicast/promisc control, suspend/resume, and optional DCA/RSS support.
- Important symbols/configuration: `struct myri10ge_priv` and `struct myri10ge_slice_state` hold per-device/per-queue state; firmware/module parameters control image choice, MSI/MSI-X, ECRC probing, queue count, MTU, watchdog, RSS hash, DCA, and interrupt coalescing; `myri10ge_send_cmd()` is the generic SRAM command doorbell; `myri10ge_load_firmware()` and `myri10ge_select_firmware()` choose aligned vs unaligned firmware based on PCIe completion behavior; `myri10ge_open()/close()` perform reset, ring setup, stats DMA programming, MTU/buffer configuration, and link up/down; `myri10ge_xmit()` and `myri10ge_rx_done()` implement the data path.
- Dependencies: Heavy reliance on firmware ABI from `myri10ge_mcp.h` and SRAM header format from `myri10ge_mcp_gen_header.h`; uses PCI, DMA API, NAPI, ethtool, firmware loader, optional DCA, and a large command set exported by onboard firmware.
- Integration role: This is both hardware driver and firmware client. Much of the NIC behavior is firmware-defined; host code mainly allocates buffers, describes DMA rings, and reacts to firmware interrupt/stat blocks.
- Risks: The file is complex and highly stateful. Recovery paths mix firmware reload, PCI config restoration, queue teardown, and workqueue/timer logic. TX descriptor packing is performance-sensitive and handles boundary splitting, checksum, and TSO manually. Firmware compatibility is strict (`1.4.x` only), and “adopt running firmware” has special-case bugs/workarounds.
- Study notes: Read in layers: 1) firmware transport/loading, 2) slice/ring allocation, 3) TX/RX fast paths, 4) watchdog/recovery. The aligned-vs-unaligned PCIe completion logic is a defining design constraint.

## `sources/bpf-next/drivers/net/ethernet/myricom/myri10ge/myri10ge_mcp.h`
- Purpose: Defines the host/firmware ABI for Myri-10G MCP commands, ring descriptors, command statuses, interrupt stats blocks, and feature constants.
- Important symbols/configuration: Firmware version requirement `MXGEFW_VERSION_MAJOR/MINOR`; descriptor structs `mcp_cmd`, `mcp_kreq_ether_send`, `mcp_kreq_ether_recv`, `mcp_irq_data`; command enum `myri10ge_mcp_cmd_type`; send flags (`MXGEFW_FLAGS_*`); RSS/DCA/TSO-related command constants.
- Dependencies: Included directly by `myri10ge.c`.
- Integration role: This header is the real device ABI. `myri10ge.c` is largely a state machine around these command/descriptor definitions.
- Risks: ABI drift would break the driver; many commands have overloaded argument semantics, and several comments describe versioned behavior differences.
- Study notes: For datapath work, focus on `mcp_kreq_ether_send`, `mcp_slot`, and `mcp_irq_data`. For control plane, focus on command enums and comments.

## `sources/bpf-next/drivers/net/ethernet/myricom/myri10ge/myri10ge_mcp_gen_header.h`
- Purpose: Defines the generic firmware header format stored in SRAM or firmware images.
- Important symbols/configuration: `MCP_HEADER_PTR_OFFSET`, MCP type tags (`MCP_TYPE_ETH`, etc.), `struct mcp_gen_header`, and `struct zmcp_info`.
- Dependencies: Used by `myri10ge.c` for firmware validation, version extraction, SRAM sizing, LED pattern support, and adoption of already-running firmware.
- Integration role: Bridges firmware image contents and runtime SRAM-resident firmware metadata.
- Risks: Driver assumes `header_length`/offset fields are trustworthy after basic bounds checks; newer firmware may extend the struct, so code must continue using offset/length validation.
- Study notes: The “fields below this comment are extensions” note explains why the driver checks offsets before touching newer fields like `led_pattern`.

## `sources/bpf-next/drivers/net/ethernet/natsemi/Kconfig`
- Purpose: Vendor menu for National Semiconductor drivers plus several specific driver toggles.
- Important symbols/configuration: Exposes `MACSONIC`, `MIPS_JAZZ_SONIC`, `NATSEMI`, `NS83820`, and `XTENSA_XT2000_SONIC`.
- Dependencies: Vary by platform (`MAC`, `MACH_JAZZ`, `PCI`, `XTENSA_PLATFORM_XT2000`).
- Integration role: Build-time switchboard for legacy NatSemi Ethernet families, including the Jazz SONIC platform driver in this subset.
- Risks: None in code terms; this just describes platform gating.
- Study notes: Helpful context that `jazzsonic.c` is one of several SONIC-family drivers, not standalone logic.

## `sources/bpf-next/drivers/net/ethernet/natsemi/Makefile`
- Purpose: Builds the various NatSemi drivers selected in Kconfig.
- Important symbols/configuration: Adds `macsonic.o`, `jazzsonic.o`, `natsemi.o`, `ns83820.o`, and `xtsonic.o` under their respective config symbols.
- Dependencies: Matching Kconfig symbols.
- Integration role: Confirms `jazzsonic.c` compiles as its own object but also includes shared SONIC logic from `sonic.c`.
- Risks: None.
- Study notes: The shared SONIC implementation pattern matters when reading `jazzsonic.c`.

## `sources/bpf-next/drivers/net/ethernet/natsemi/jazzsonic.c`
- Purpose: Platform driver glue for the SONIC Ethernet controller on MIPS Jazz systems, wrapping shared SONIC logic with Jazz-specific probing, MMIO register access, and resource management.
- Important symbols/configuration: `SONIC_READ/WRITE` macros use `dev->base_addr`; `known_revisions[]` checks silicon revision instead of MAC prefix; `sonic_probe1()` validates hardware, resets the controller, reads the MAC from CAP registers, sets `lp->dma_bitmode = SONIC_BITMODE32`, allocates descriptors, and installs `sonic_netdev_ops`; `jazz_sonic_probe()` allocates/registers the netdev and sets platform resources; shared implementation is pulled in by `#include "sonic.c"`.
- Dependencies: Platform device resources, DMA API, Jazz architecture headers, and the shared SONIC support from `sonic.h`/`sonic.c`.
- Integration role: Thin board/platform adaptation layer for the generic SONIC core.
- Risks: The `SONIC_READ/WRITE` macros cast `base_addr` directly to `volatile unsigned int *`, so this code assumes a very specific MMIO model. Inclusion of `sonic.c` means behavior is split between local glue and external shared code not shown here.
- Study notes: Distinguish what is local here from what comes from `sonic.c`: open/close wrappers, probe logic, and resource lifetime are local; packet handling and most controller behavior are inherited.
