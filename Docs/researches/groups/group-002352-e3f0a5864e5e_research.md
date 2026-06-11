## `sources/bpf-next/drivers/net/arcnet/com20020.c`
- Purpose: COM20020 ARCnet chipset core for common register/memory access, reset/probe validation, `net_device_ops`, and per-device hardware callback wiring into the generic ARCnet stack.
- Important symbols/config: `com20020_check()` does reset, setup register programming, signature-byte validation (`TESTvalue`), and status checks; `com20020_found()` populates `arcnet_local.hw`, programs node/setup registers, requests IRQ, and registers the netdev; `com20020_netdev_open/close()` toggle `TXENcfg`; `com20020_set_mc_list()` only flips `PROMISCset`.
- Dependencies/integration: tightly coupled to `arcdevice.h` abstractions (`arcnet_*` I/O helpers, `arcnet_open/close`, `arcnet_interrupt`, `arcnet_send_packet`, `arcnet_set_addr`) and `com20020.h` register/subaddress definitions; exports `com20020_check`, `com20020_found`, and `com20020_netdev_ops` for PCI/ISA/PCMCIA front-ends.
- Risks/study notes: setup/clock programming is register-order sensitive and uses delays (`udelay`, `mdelay`); `clockrates[...]` indexing is visibly fragile and may go out of expected range if `setup/setup2` bits are unexpected; reset paths mutate `lp->config` in several places, so tracing config bit lifetime is important.

## `sources/bpf-next/drivers/net/arcnet/com20020.h`
- Purpose: shared COM20020 declarations for front-end drivers plus chipset register/subregister constants and small PCI-side data structures.
- Important symbols/config: `struct com20020_pci_card_info`, `com20020_priv`, `com20020_dev` define per-card/per-channel bookkeeping including LED class devices and BAR/channel maps; register macros name the 8-port I/O layout; subregister constants (`SUB_NODE`, `SUB_SETUP1`, `SUB_SETUP2`) encode indexed register bank usage.
- Dependencies/integration: includes `<linux/leds.h>` because PCI variants expose LEDs; relies on `struct arcnet_local` and `arcnet_outb()` in inline `com20020_set_subaddress()`, which either rewrites low config bits for subaddresses `< 4` or uses the dedicated subaddress register for extended banks.
- Risks/study notes: `com20020_set_subaddress()` mutates `lp->config` as a side effect, so callers must treat `lp->config` as both cached config and current subaddress carrier; PCI support is only partially visible here, but these structs are the ABI contract across COM20020 front-ends.

## `sources/bpf-next/drivers/net/arcnet/com20020_cs.c`
- Purpose: PCMCIA attachment layer for COM20020 cards, handling device allocation, PCMCIA resource negotiation, probe/config, suspend/resume, and teardown.
- Important symbols/config: module params `node`, `timeout`, `backplane`, `clockp`, `clockm` seed `arcnet_local`; `com20020_probe()` allocates `com20020_dev` + ARCnet netdev and calls `com20020_config()`; `com20020_config()` requests I/O, enables the socket, runs `com20020_check()`, sets `ARC_CAN_10MBIT`, then calls `com20020_found()`.
- Dependencies/integration: depends on PCMCIA core (`pcmcia_request_io`, `pcmcia_enable_device`, IDs table, `module_pcmcia_driver`) and on COM20020 core exported functions; detach explicitly calls `unregister_netdev()` and `free_irq()` because IRQ registration is done by core logic, not Card Services.
- Risks/study notes: `com20020_detach()` assumes `unregister_netdev()` is valid even after partial setup; error paths collapse many failures into `-ENODEV`; resume only replays a reset/config toggle and does not re-run full discovery, so recovery behavior depends on core ARCnet state.

## `sources/bpf-next/drivers/net/arcnet/com9026.h`
- Purpose: register map for the older COM9026 ARCnet controller used by COM90xx drivers.
- Important symbols/config: defines I/O offsets for status, command, config, reset, memory data, and memory address high/low registers; `COM9026_REG_R_STATION` documents station ID at offset 1.
- Dependencies/integration: included by both `com90io.c` and `com90xx.c`; it is the shared hardware ABI for I/O-mapped and shared-memory variants.
- Risks/study notes: this header is deliberately minimal; semantics like `IOMAPflag`, `ENABLE16flag`, `TESTvalue`, and status bits come from `arcdevice.h`, so understanding full register behavior requires reading both layers.

## `sources/bpf-next/drivers/net/arcnet/com90io.c`
- Purpose: driver for COM90xx ARCnet cards using I/O-mapped packet memory instead of shared memory.
- Important symbols/config: `com90io_probe()` validates fixed I/O base, resets the card, checks status/signature, optionally auto-probes IRQ, then hands off to `com90io_found()`; `com90io_found()` requests IRQ/I/O region, installs `arcnet_local.hw` callbacks, switches config to I/O-mapped 8-bit mode, reads station ID from card memory, and registers the netdev; module params are `io`, `irq`, `device`.
- Dependencies/integration: uses COM9026 register layout and generic ARCnet helpers for packet I/O and interrupt handling; `com90io_reset()` and buffer copy helpers back the ARCnet core’s transmit/receive path.
- Risks/study notes: there is no real autoprobe for base I/O, only validation of a user-supplied address; mode is switched back out of `IOMAPflag` on module exit for compatibility with the memory-mapped driver; IRQ autoprobe depends on post-reset `NORXflag` behavior and is hardware-timing sensitive.

## `sources/bpf-next/drivers/net/arcnet/com90xx.c`
- Purpose: driver for COM90xx ARCnet cards with memory-mapped shared packet RAM, including multi-stage autoprobe across I/O ports and shared-memory windows.
- Important symbols/config: `com90xx_probe()` implements staged discovery: reserve/reset candidate ports, scan shared-memory ranges for `TESTvalue`, verify writable mirrors, correlate ports to memory by reset effects, and call `com90xx_found()`; `com90xx_found()` allocates the netdev, determines mirror extent, reserves memory/IRQ, ioremaps packet RAM, installs hardware callbacks, reads station ID, and registers the device.
- Dependencies/integration: depends on COM9026 register definitions, `ioremap`/`request_mem_region`, IRQ probing, and ARCnet core callbacks; keeps global `cards[]/numcards` for multiple detected devices and exposes boot/module params `io`, `irq`, `shmem`, `device`.
- Risks/study notes: probe logic is intentionally conservative and complex; mirror detection mutates the signature byte and relies on precise shared-memory alias behavior; stage-5 logging uses `*p` while iterating by `index`, which is worth sanity-checking during study because it is easy to misread.

## `sources/bpf-next/drivers/net/arcnet/rfc1051.c`
- Purpose: ARCnet RFC1051 “simple standard” encapsulation module mapping ARCnet payloads to Linux Ethernet-style protocol handling.
- Important symbols/config: `rfc1051_proto` registers `rx`, `build_header`, and `prepare_tx`; init maps both RFC1051 IP and ARP ARCnet protocol IDs into `arc_proto_map` and may claim broadcast fallback; `type_trans()` strips ARCnet headers and returns `ETH_P_IP` or `ETH_P_ARP`.
- Dependencies/integration: plugs into generic ARCnet protocol registration via globals from `arcdevice.h`; receive path allocates an `skb`, copies already-prefetched header bytes plus remaining payload from card memory, then hands it to `netif_rx()`.
- Risks/study notes: unknown RFC1051 protocol values are treated as receive CRC errors; `prepare_tx()` relies on exact ARCnet offset rules for 256-byte vs 512-byte buffers, so packet layout math is the main thing to verify when tracing data-plane bugs.

## `sources/bpf-next/drivers/net/arcnet/rfc1201.c`
- Purpose: ARCnet RFC1201 “standard” encapsulation with support for more L3 protocols and split-packet segmentation/reassembly.
- Important symbols/config: `rfc1201_proto` registers `continue_tx()` in addition to `prepare_tx()`; `rx()` handles unsplit packets, exception packets (`split_flag == 0xFF`), and multi-segment reassembly via `lp->rfc1201.incoming[saddr]`; `build_header()` assigns ARC protocol IDs and increments `lp->rfc1201.sequence`; `prepare_tx()/continue_tx()` drive segmentation when payload exceeds `XMTU`.
- Dependencies/integration: uses ARCnet core copy helpers and per-device reassembly state in `arcnet_local`; maps IPv4, IPv6, ARP/RARP, and IPX-ish protocols into `arc_proto_map`.
- Risks/study notes: split-packet logic is the critical complexity: sequence tracking, duplicate handling, abort behavior, and `numpackets <= 16` are all correctness boundaries; sequence assignment uses `htons(lp->rfc1201.sequence++)`, so readers should note network-endian storage in the in-memory header template.

## `sources/bpf-next/drivers/net/bareudp.c`
- Purpose: generic virtual netdevice for “bare” UDP encapsulation of non-Ethernet payloads such as IPv4/IPv6 and MPLS, configured through rtnetlink.
- Important symbols/config: `struct bareudp_dev` stores per-device ethertype/port/socket/GRO state; RX path `bareudp_udp_encap_recv()` decapsulates UDP, infers inner protocol based on configured ethertype plus `multi_proto_mode`, attaches metadata dst, handles ECN decapsulation, and feeds GRO; TX path is split between `bareudp_xmit_skb()` and `bareudp6_xmit_skb()` for IPv4/IPv6 outer tunnels using `skb_tunnel_info`; netlink config comes from `bareudp_policy`, `bareudp2info()`, `bareudp_configure()`, and `bareudp_link_ops`.
- Dependencies/integration: built on UDP tunnel helpers (`setup_udp_tunnel_sock`, `udp_tunnel_*_dst_lookup`, `udp_tunnel*_xmit_skb`), metadata dst, GRO cells, per-net namespace registration, and rtnl link creation; `ndo_fill_metadata_dst` precomputes source addressing and ports for offloaded users.
- Risks/study notes: uniqueness is enforced only by UDP destination port within a netns, not by full `(port, ethertype)` tuple; RX protocol inference is intentionally strict and drops mismatches; socket lifetime uses RCU plus `synchronize_net()`, so study shutdown/open races around `bareudp->sock` carefully.

## `sources/bpf-next/drivers/net/bonding/Makefile`
- Purpose: build composition for the bonding driver.
- Important symbols/config: `obj-$(CONFIG_BONDING) += bonding.o`; `bonding-objs` aggregates core mode, sysfs, debugfs, netlink, and options units; `proc-$(CONFIG_PROC_FS)` conditionally adds `bond_procfs.o`.
- Dependencies/integration: the file expresses link-time composition rather than runtime behavior; `bonding.o` is a multi-object module assembled from the listed sources.
- Risks/study notes: object inclusion is configuration-sensitive, especially procfs; debugfs is always listed here, but the source internally compiles to stubs when `CONFIG_DEBUG_FS` or netns conditions disable it.

## `sources/bpf-next/drivers/net/bonding/bond_3ad.c`
- Purpose: IEEE 802.3ad / 802.1AX LACP implementation for bonding, including packet formats, port/aggregator state machines, partner negotiation, active aggregator selection, and statistics export.
- Important symbols/config: core state machines are `ad_rx_machine`, `ad_periodic_machine`, `ad_mux_machine`, `ad_tx_machine`, `ad_churn_machine`, plus selection logic `ad_port_selection_logic` and `ad_agg_selection_logic`; timer conversion is centralized in `__ad_timer_to_ticks()`; user-visible policy pivots on `bond->params` such as `ad_select`, `lacp_active`, `lacp_fast`, `min_links`, and `coupled_control`; exported entry points include slave bind/unbind, speed/link change handlers, RX indication, active aggregator info, stats fill, and the periodic work handler.
- Dependencies/integration: tightly integrated with `struct bonding`, `struct slave`, `BOND_AD_INFO`, `SLAVE_AD_INFO`, workqueues, RTNL/RCU/spinlock coordination, and bonding’s slave enable/disable helpers; LACP/marker frames are emitted through `dev_queue_xmit()` using a dedicated multicast MAC.
- Risks/study notes: correctness depends on lock discipline (`mode_lock`, RCU, RTNL) because RX indications and periodic work both touch the same state; aggregator reselection semantics differ by `ad_select` mode and contain several partner/no-partner edge cases; the file is state-machine heavy, so tracing `sm_vars` bit transitions is the most effective study path.

## `sources/bpf-next/drivers/net/bonding/bond_alb.c`
- Purpose: transmit load balancing (TLB) and adaptive load balancing (ALB/RLB) mode implementation, covering per-destination TX slave selection, receive load balancing via ARP rewriting, MAC shuffling, and periodic learning/update work.
- Important symbols/config: TLB uses `tlb_client_info` hash state, `tlb_choose_channel()`, and `tlb_clear_slave()` to assign flows by load; RLB uses `rlb_client_info` tables keyed by ARP-derived IP hashes, with `rlb_choose_channel()`, `rlb_update_rx_clients()`, `rlb_rebalance()`, and ARP receive hook `rlb_arp_recv()`; MAC-management helpers such as `alb_set_slave_mac_addr()`, `alb_swap_mac_addr()`, `alb_fasten_mac_swap()`, and `alb_handle_addr_collision_on_attach()` are central to ALB correctness.
- Dependencies/integration: tied into bonding through exported init/deinit, slave lifecycle hooks, active-slave changes, and transmit selectors (`bond_xmit_tlb_slave_get`, `bond_xmit_alb_slave_get`); depends on ARP/IPv6/ND parsing, VLAN tagging helpers, upper-device walks, and periodic workqueue execution in `bond_alb_monitor()`.
- Risks/study notes: this file is full of stateful tables plus MAC address side effects, so race analysis matters; comments explicitly require RTNL or `mode_lock` in many helpers and the behavior depends on honoring that contract; RLB correctness is especially dependent on ARP timing, client update retries/delays, and switch learning behavior.

## `sources/bpf-next/drivers/net/bonding/bond_debugfs.c`
- Purpose: optional debugfs exposure for bonding internals, currently focused on showing the ALB receive-load-balancing hash table.
- Important symbols/config: under `CONFIG_DEBUG_FS && !CONFIG_NET_NS`, `bond_debug_rlb_hash_show()` prints `ip_src`, `ip_dst`, destination MAC, and assigned slave from `BOND_ALB_INFO(bond).rx_hashtbl`; `bond_debug_register/unregister/reregister()` manage per-bond directories below a global `bonding` root.
- Dependencies/integration: depends on debugfs, seq_file, bonding core types, and ALB data structures; outside the config guard the same symbols compile to no-op stubs, preserving call sites.
- Risks/study notes: debugfs support is intentionally disabled when network namespaces are enabled, which is a notable visibility gap; table dump holds `bond->mode_lock` while iterating, so it reflects a consistent snapshot but can still only show ALB mode state.
