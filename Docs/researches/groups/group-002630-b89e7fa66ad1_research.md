## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_handlers.c`
- Purpose: ingress/egress datapath glue for RMNET virtual devices and bridge mode. It classifies incoming raw/MAP frames, resolves mux endpoints, fixes skb metadata, and sends packets either into GRO (`gro_cells_receive`) or back out with `dev_queue_xmit`.
- Important symbols: `rmnet_rx_handler()` is the RX hook entry; `rmnet_egress_handler()` is the VND TX exit path; `rmnet_map_ingress_handler()`/`rmnet_map_egress_handler()` implement MAP framing; `rmnet_set_skb_proto()` infers `ETH_P_IP`/`ETH_P_IPV6`/`ETH_P_MAP` from payload byte 0.
- Dependencies/integration: depends on endpoint/port lookup from `rmnet_config.h`, checksum/header helpers from `rmnet_map.*`, per-device stats/GRO from `rmnet_vnd.*`, and `struct rmnet_priv`/`struct rmnet_port` internals. `rmnet_vnd_start_xmit()` in `rmnet_vnd.c` feeds into `rmnet_egress_handler()`.
- Risks: ingress linearizes every skb up front; malformed MAP headers, bad mux IDs, missing endpoints, or checksum/header processing failures drop the packet immediately. Egress aggregation returns `-EINPROGRESS` to keep ownership in the aggregator; callers must not free in that case.
- Study notes: `RMNET_EPMODE_VND` terminates packets into a logical rmnet device; `RMNET_EPMODE_BRIDGE` just forwards to `bridge_ep`. MAP v5 checksum-offload packets require `MAP_NEXT_HEADER_FLAG` and an extra header before protocol detection.

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_handlers.h`
- Purpose: public handler interface for the RMNET datapath.
- Important symbols: `rmnet_egress_handler(struct sk_buff *skb)` and `rmnet_rx_handler(struct sk_buff **pskb)`.
- Dependencies/integration: includes `rmnet_config.h` for `rx_handler_result_t` and shared RMNET types/flags; consumed by the VND driver and likely registration code elsewhere.
- Risks/study notes: header is intentionally thin; behavior is defined entirely in `rmnet_handlers.c`, so call sites must understand ownership semantics (`RX_HANDLER_CONSUMED`, skb freed on many error paths).

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_map.h`
- Purpose: MAP protocol API surface plus MAP command definitions.
- Important symbols/config: `struct rmnet_map_control_command` is packed/aligned for on-wire command layout; `enum rmnet_map_commands` defines flow enable/disable commands; function prototypes cover deaggregation, header insertion, command handling, checksum offload, and TX aggregation control.
- Dependencies/integration: uses `<linux/if_rmnet.h>` for on-wire MAP structs/flags and RMNET-specific checksum header types. This header is the contract between handlers, MAP command code, MAP data code, and VND code.
- Risks/study notes: ABI-sensitive bitfields (`cmd_type:2`, `ip_family:2`) and flexible-array command payload mean layout changes would be dangerous. `rmnet_map_add_map_header()` may fail if tailroom is insufficient when padding is requested.

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_map_command.c`
- Purpose: handles RMNET MAP control frames, currently flow enable/disable.
- Important symbols: `rmnet_map_command()` dispatches on `command_name`; `rmnet_map_do_flow_control()` resolves mux ID to endpoint VND and calls `rmnet_vnd_do_flow_control()`; `rmnet_map_send_ack()` mutates the inbound skb into an ACK and transmits it via the underlying device’s `ndo_start_xmit`.
- Dependencies/integration: depends on MAP header layout, endpoint lookup from `rmnet_config.h`, and queue control in `rmnet_vnd.c`.
- Risks: unsupported/invalid commands free the skb and do not ACK; only `RMNET_MAP_COMMAND_ACK` triggers a reply, despite comments mentioning N/ACK. ACK transmission grabs `netif_tx_lock()` and directly invokes `ndo_start_xmit`, so driver TX path assumptions matter.
- Study notes: the code deliberately ignores per-IP-family flow control and toggles a single VND queue state.

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_map_data.c`
- Purpose: core RMNET MAP data-plane implementation: checksum validation/offload metadata, MAP header build/parse, frame deaggregation, and uplink aggregation.
- Important symbols: `rmnet_map_checksum_downlink_packet()` validates v4/v6 trailer-based checksum offload; `rmnet_map_checksum_uplink_packet()` emits v4 or v5 UL metadata; `rmnet_map_process_next_hdr_packet()` handles MAPv5 “next header”; `rmnet_map_deaggregate()` splits aggregated frames; `rmnet_map_tx_aggregate()` coalesces outgoing MAP frames using `hrtimer` + workqueue state in `struct rmnet_port`.
- Dependencies/integration: tied to skb checksum state (`CHECKSUM_PARTIAL`, `CHECKSUM_UNNECESSARY`), Linux IP/TCP/UDP helpers, and RMNET per-port aggregation fields/config from `rmnet_config.h`. Used directly by `rmnet_handlers.c` and indirectly exposed via ethtool coalesce in `rmnet_vnd.c`.
- Risks: many parser paths hard-fail on malformed lengths/flags; MAPv5 data packets without `MAP_NEXT_HEADER_FLAG` are treated as invalid during deaggregation. Aggregation mutates ownership and timing under `agg_lock`; race-sensitive code uses `agg_state == -EINPROGRESS` as a state flag. IPv6 checksum handling assumes no extension headers.
- Study notes: v4/v6 UL checksum offload complements transport checksum fields before transmit. Sparse traffic bypasses aggregation via `RMNET_AGG_BYPASS_TIME_NSEC`; configured defaults are `4096` bytes, `1` frame, `800` usec.

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_private.h`
- Purpose: small internal constants and RMNET endpoint mode definitions.
- Important symbols/config: packet/MTU/headroom defaults (`RMNET_MAX_PACKET_SIZE`, `RMNET_DFLT_PACKET_SIZE`, `RMNET_NEEDED_HEADROOM`, `RMNET_TX_QUEUE_LEN`) and mode constants `RMNET_EPMODE_VND` / `RMNET_EPMODE_BRIDGE`.
- Dependencies/integration: consumed by handlers and VND setup code.
- Risks/study notes: this is not a full private-struct header; actual `struct rmnet_priv`/`struct rmnet_port` definitions live elsewhere. `RMNET_NEEDED_HEADROOM` is only a fixed baseline; effective runtime headroom is recalculated from MAP checksum mode in `rmnet_vnd.c`.

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_vnd.c`
- Purpose: virtual netdevice implementation for RMNET logical interfaces, including stats, MTU/headroom policy, ethtool stats/coalesce, and bridge-slave hooks.
- Important symbols: `rmnet_vnd_start_xmit()` hands packets to `rmnet_egress_handler()`; `rmnet_vnd_setup()` configures the raw-IP netdevice (`ARPHRD_RAWIP`, no L2 header); `rmnet_vnd_newlink()` registers a mux-backed logical device; `rmnet_vnd_do_flow_control()` stops/wakes the TX queue.
- Dependencies/integration: uses handler entry points from `rmnet_handlers.h`, MAP aggregation/config helpers from `rmnet_map.h`, and endpoint/port lookup plus rtnl link ops from `rmnet_config.h`. RX/TX accounting is split between per-CPU packet stats and checksum-specific `ethtool` stats in `priv->stats`.
- Risks: `rmnet_vnd_change_mtu()` assumes `rmnet_get_port_rtnl(priv->real_dev)` succeeds and derives usable MTU from current MAP headroom; mismatched real-device MTU changes require `rmnet_vnd_validate_real_dev_mtu()` / `rmnet_vnd_update_dev_mtu()` to run correctly elsewhere. `needed_headroom` set in setup is static, but real headroom enforcement is dynamic.
- Study notes: ethtool coalesce is repurposed to configure RMNET uplink aggregation (`tx_aggr_max_bytes`, `tx_aggr_max_frames`, `tx_aggr_time_usecs`). `hw_features` advertise RX checksum, IPv4/IPv6 TX checksum, and scatter-gather.

## `sources/bpf-next/drivers/net/ethernet/qualcomm/rmnet/rmnet_vnd.h`
- Purpose: exported VND API for RMNET link management and datapath accounting.
- Important symbols: creation/deletion (`rmnet_vnd_newlink`, `rmnet_vnd_dellink`), queue control (`rmnet_vnd_do_flow_control`), RX/TX fixups/stats, setup, and real-device MTU validation/update helpers.
- Dependencies/integration: consumed by handler code and likely rtnl/newlink plumbing elsewhere.
- Risks/study notes: callers need to honor the split between logical VND state and underlying real device state; `rx_fixup`/`tx_fixup` are stats hooks, not skb rewriters beyond accounting.

## `sources/bpf-next/drivers/net/ethernet/rdc/Kconfig`
- Purpose: Kconfig menu for RDC Ethernet drivers.
- Important symbols/config: `NET_VENDOR_RDC` gates the submenu; `R6040` is the actual driver option, `tristate`, `depends on PCI`, and selects `CRC32`, `MII`, `PHYLIB`.
- Dependencies/integration: drives build inclusion of `r6040.o` via the matching Makefile.
- Risks/study notes: no hidden tuning knobs here; enabling vendor menu alone does not build anything.

## `sources/bpf-next/drivers/net/ethernet/rdc/Makefile`
- Purpose: build mapping for RDC Ethernet drivers.
- Important symbols/config: `obj-$(CONFIG_R6040) += r6040.o`.
- Dependencies/integration: tied directly to the `R6040` Kconfig symbol.
- Risks/study notes: single-object driver; no split compilation units.

## `sources/bpf-next/drivers/net/ethernet/rdc/r6040.c`
- Purpose: full PCI/NAPI PHYLIB driver for RDC R6040 Fast Ethernet MACs using descriptor rings in coherent DMA memory.
- Important symbols: register/bit definitions dominate the file; `struct r6040_descriptor` is the ring ABI; `struct r6040_private` holds ring pointers, MDIO bus, NAPI, and MAC state. Main flow is `r6040_init_one()` -> `r6040_open()`/`r6040_up()` -> IRQ/NAPI (`r6040_interrupt`, `r6040_poll`, `r6040_rx`, `r6040_tx`) -> `r6040_close()`/remove.
- Dependencies/integration: depends on PCI, DMA API, PHYLIB/mdiobus, netdevice ops, and coherent DMA rings. `r6040_mii_probe()` attaches the first discovered PHY in the private mdiobus.
- Risks: RX/TX mapping paths do not check `dma_mapping_error()`, unlike newer drivers. Stats are mostly legacy `dev->stats`; TX completion inspects a shared `MLSR` status register rather than per-descriptor error bits. `r6040_reset_mac()` waits for `MAC_RST` to become set rather than cleared, which is unusual but must match this hardware’s semantics.
- Study notes: multicast filtering uses either three exact MID registers or a CRC32 hash table. `r6040_up()` includes undocumented PHY writes marked “improve performance (by RDC guys)”, worth treating as vendor magic.

## `sources/bpf-next/drivers/net/ethernet/realtek/8139cp.c`
- Purpose: PCI/MMIO/NAPI driver for RTL-8139C+ family using descriptor rings, DMA-mapped RX/TX skbs, checksum offload, VLAN offload, TSO, WOL, EEPROM access, and simple MII management.
- Important symbols: `struct cp_private` is the driver core; `struct cp_desc` is the hardware descriptor ABI; `cp_rx_poll()` and `cp_interrupt()` split RX work through NAPI while TX completion stays in interrupt context; `cp_start_xmit()` supports fragmented skbs and offload flags; `cp_init_one()` handles capability probing and DMA width selection.
- Dependencies/integration: uses PCI + DMA API, NAPI, `mii_if_info`, ethtool EEPROM/WOL/ringparam ops, and VLAN helpers. Kconfig exposes it via `CONFIG_8139CP`.
- Risks: fragmented TX uses `dma_map_single()` on `skb_frag_address()`, which assumes direct addressability of frag data. Several hardware behaviors are explicitly quirky: Tx ring address must be written after enabling C+ mode, and resume comments admit RX ring depletion risk. RX only accepts whole frames; fragmented receive frames are dropped and counted in `cp_stats.rx_frags`.
- Study notes: the driver rejects early 8139 revisions and tells the user to use `8139too`; `cp_set_features()` toggles RX checksum and RX VLAN stripping in `CpCmd`; EEPROM length is inferred by signature `0x8129`.

## `sources/bpf-next/drivers/net/ethernet/realtek/8139too.c`
- Purpose: older RTL-8129/8130/8139 driver built around a single DMA RX ring buffer and four TX bounce buffers rather than descriptor-based scatter-gather.
- Important symbols: `struct rtl8139_private` holds RX ring DMA buffer, TX bounce buffers, MII state, delayed-work media/twister logic, and stats. Core flow is `rtl8139_init_one()` -> `rtl8139_open()`/`rtl8139_hw_start()` -> IRQ + NAPI RX (`rtl8139_interrupt`, `rtl8139_poll`, `rtl8139_rx`) plus direct TX register kick in `rtl8139_start_xmit()`.
- Dependencies/integration: uses PCI, optional PIO/MMIO selection, NAPI, generic MII ioctl helpers, WOL ethtool support, and Kconfig feature switches (`8139TOO_PIO`, `8139TOO_TUNE_TWISTER`, `8139TOO_8129`, `8139_OLD_RX_RESET`).
- Risks: TX copies every skb into fixed bounce buffers and drops oversized frames beyond `TX_BUF_SIZE`; RX error handling can reset the receiver aggressively and optionally use legacy reset logic. The delayed-work “twister” tuning is explicitly undocumented vendor magic and only relevant for certain chip revisions/cabling cases.
- Study notes: the driver deliberately rejects enhanced 8139C+ silicon and points to `8139cp`. Hardware offloads are minimal; `NETIF_F_SG`/`NETIF_F_HW_CSUM` are exposed via software copy-and-checksum assistance rather than true NIC capability.

## `sources/bpf-next/drivers/net/ethernet/realtek/Kconfig`
- Purpose: Kconfig menu for Realtek Ethernet drivers in this subtree.
- Important symbols/config: vendor gate `NET_VENDOR_REALTEK`; legacy 10/100 drivers `8139CP` and `8139TOO`; tuning toggles `8139TOO_PIO`, `8139TOO_TUNE_TWISTER`, `8139TOO_8129`, `8139_OLD_RX_RESET`; newer drivers `R8169`, optional `R8169_LEDS`, and `RTASE`.
- Dependencies/integration: symbol selections match the Realtek Makefile and driver feature requirements (`CRC32`, `MII`, `PHYLIB`, `FW_LOADER`, `LEDS_TRIGGER_NETDEV`, etc.).
- Risks/study notes: multiple mutually relevant drivers coexist; both 8139 drivers contain runtime chip checks to steer the right hardware to the right driver despite overlapping PCI IDs.

## `sources/bpf-next/drivers/net/ethernet/realtek/Makefile`
- Purpose: build mapping for Realtek Ethernet drivers.
- Important symbols/config: `8139cp.o`, `8139too.o`, composite `r8169.o` built from `r8169_main.o r8169_firmware.o r8169_phy_config.o` plus optional `r8169_leds.o`, and subdirectory build for `rtase/`.
- Dependencies/integration: directly mirrors Kconfig symbols `CONFIG_8139CP`, `CONFIG_8139TOO`, `CONFIG_R8169`, `CONFIG_R8169_LEDS`, `CONFIG_RTASE`.
- Risks/study notes: `r8169` is multi-object, so headers like `r8169.h` and helpers like `r8169_firmware.c` / `r8169_leds.c` are internal implementation units, not standalone drivers.

## `sources/bpf-next/drivers/net/ethernet/realtek/r8169.h`
- Purpose: internal shared declarations for the multi-file `r8169` driver family.
- Important symbols: large `enum mac_version` enumerates supported RTL8168/8169/8125 MAC revisions and documents removed/merged versions; forward declarations expose firmware, PHY-config, ADC/efuse helpers, and optional LED support APIs.
- Dependencies/integration: included by `r8169_firmware.c`, `r8169_leds.c`, and presumably `r8169_main.c` / PHY-config units not shown here. Uses `struct rtl8169_private` as the central opaque driver state.
- Risks/study notes: this header is version-ABI glue across compilation units; the enum values matter for switch dispatch elsewhere, so reordering would be dangerous.

## `sources/bpf-next/drivers/net/ethernet/realtek/r8169_firmware.c`
- Purpose: validates and executes Realtek PHY/microcontroller firmware scripts used by the `r8169` family.
- Important symbols: `struct fw_info` describes the optional wrapped firmware format; `rtl_fw_request_firmware()` loads and validates; `rtl_fw_format_ok()` accepts either wrapped or raw opcode streams; `rtl_fw_data_ok()` bounds-checks jumps/skips; `rtl_fw_write_firmware()` interprets the mini instruction set (`PHY_READ`, `PHY_WRITE`, `PHY_MDIO_CHG`, `PHY_DELAY_MS`, etc.).
- Dependencies/integration: depends on `struct rtl_fw` callbacks from `r8169_firmware.h` and firmware loading APIs. It switches between normal PHY MDIO access and MAC MCU access at runtime based on `PHY_MDIO_CHG`.
- Risks: firmware is effectively executable bytecode; validation is critical because the interpreter supports backward jumps (`PHY_BJMPN`) and relative skips. The wrapped format uses whole-file checksum==0 semantics, so corrupted packaging is rejected early.
- Study notes: `magic == 0` means “wrapped header present”; nonzero `magic` falls back to legacy raw-opcode firmware with version string derived from filename.

## `sources/bpf-next/drivers/net/ethernet/realtek/r8169_firmware.h`
- Purpose: firmware helper types and public API for the `r8169` firmware interpreter.
- Important symbols: callback typedefs `rtl_fw_write_t`/`rtl_fw_read_t`; `RTL_VER_SIZE`; `struct rtl_fw`, which bundles device pointers, callback table, firmware blob, version string, and parsed opcode span.
- Dependencies/integration: used by `r8169_firmware.c` and whichever `r8169` main/PHY code constructs firmware requests.
- Risks/study notes: `rtl_fw` assumes caller supplies four access callbacks covering both PHY and MAC-MCU register spaces; firmware execution safety depends on those callbacks matching the target silicon.

## `sources/bpf-next/drivers/net/ethernet/realtek/r8169_leds.c`
- Purpose: optional LED class-device integration for `r8169` family NIC LEDs, exposing hardware netdev-trigger control.
- Important symbols: `struct r8169_led_classdev` wraps `led_classdev` plus netdevice/index; separate control paths exist for RTL8168 (`rtl8168_*`) and RTL8125 (`rtl8125_*`). `r8169_trigger_mode_is_valid()` rejects half/full-duplex trigger combinations and requires RX/TX activity to be paired.
- Dependencies/integration: depends on LED core, `TRIGGER_NETDEV_*` flags, and hardware accessors declared in `r8169.h` but implemented elsewhere. `rtl8168_init_leds()` / `rtl8125_init_leds()` allocate arrays of LED devices; `r8169_remove_leds()` unregisters them.
- Risks: registration errors are intentionally ignored, so LED support is best-effort. For RTL8168, unsupported “Option2” mode is forcibly cleared when read back.
- Study notes: each LED is named through `r8169_get_led_name()`, is retained at shutdown, and advertises `hw_control_trigger = "netdev"` so userspace can bind standard netdev LED semantics directly to NIC hardware.
