## `sources/bpf-next/drivers/net/wan/hdlc.c`
- Purpose: generic HDLC core that owns protocol registration/attachment, device lifecycle glue, RX dispatch for `ETH_P_HDLC`, and carrier-change handling for WAN HDLC netdevices.
- Important symbols/config: `first_proto` is the global protocol list; `hdlc_open()/hdlc_close()` serialize protocol open/start/stop semantics; `attach_hdlc_protocol()/detach_hdlc_protocol()` manage `hdlc->proto`, per-protocol state allocation, and module refs; `hdlc_setup_dev()` resets device fields back to raw HDLC defaults.
- Dependencies: Linux netdevice notifier chain, `packet_type` RX hook, `struct hdlc_device`/`struct hdlc_proto` from `<linux/hdlc.h>`, and hardware-driver callbacks `hdlc->attach`/`hdlc->xmit`.
- Integration role: every protocol module in this directory plugs into this core via `register_hdlc_protocol()`, while hardware drivers call exported helpers like `alloc_hdlcdev()`, `hdlc_open()`, `hdlc_close()`, and `hdlc_ioctl()`.
- Risks/study notes: RX accepts only `init_net`; non-init namespaces are dropped. Protocol detach is guarded by `NETDEV_PRE_TYPE_CHANGE` notifiers, so protocol swaps can fail. State transitions depend on `state_lock` plus the documented serialization contract in the file header.

## `sources/bpf-next/drivers/net/wan/hdlc_cisco.c`
- Purpose: Cisco HDLC encapsulation plus Cisco keepalive/address negotiation on top of the generic HDLC core.
- Important symbols/config: `struct cisco_state` tracks keepalive timers, seq/ack, and link-up state; `cisco_keepalive_send()` emits control packets; `cisco_rx()` parses `CISCO_KEEPALIVE`, `CISCO_SYS_INFO`, address request/reply, and keepalive request packets; `cisco_ioctl()` installs this protocol and validates `interval >= 1`, `timeout >= 2`.
- Dependencies: generic HDLC core (`attach_hdlc_protocol()`), IPv4 interface config via `__in_dev_get_rcu()`, timers, and netdevice dormant state APIs.
- Integration role: sets `dev->header_ops`, `hard_header_len`, and `ARPHRD_CISCO`, then relies on core carrier events to start/stop its keepalive timer.
- Risks/study notes: link state is inferred from keepalive ack progression and can flap if seq handling diverges. Only IPv4 address replies are supported. Unsupported protocols are dropped as `NET_RX_DROP`, so mixed traffic on the line must match Cisco HDLC expectations.

## `sources/bpf-next/drivers/net/wan/hdlc_fr.c`
- Purpose: Frame Relay protocol support, including PVC management, LMI processing for ANSI/CCITT/Cisco modes, and optional bridged Ethernet PVCs.
- Important symbols/config: `struct frad_state` stores FR/LMI settings and global link state; `struct pvc_device` represents a DLCI with `main` and/or `ether` child netdevices; `fr_lmi_send()/fr_lmi_recv()` implement DCE/DTE LMI state machines; `fr_add_pvc()/fr_del_pvc()` dynamically create/remove `pvc%d` and `pvceth%d`.
- Dependencies: generic HDLC core, Ethernet helpers, netdevice registration, timers, and Frame Relay constants from `<linux/hdlc.h>`.
- Integration role: the main FRAD device attaches to generic HDLC, then fans traffic out to per-PVC child interfaces based on DLCI and SNAP/NLPID parsing.
- Risks/study notes: a lot of behavior depends on `settings.dce` and `settings.lmi`; reading the header comment is important because `exist/new/active` semantics are subtle. PVC state updates are distributed across LMI receive, LMI send, and open/close paths. Child device lifetime and `dce_pvc_count` must stay synchronized.

## `sources/bpf-next/drivers/net/wan/hdlc_ppp.c`
- Purpose: PPP over HDLC with in-kernel handling of LCP/IPCP/IPV6CP state machines, basic config negotiation, and LCP echo keepalives.
- Important symbols/config: `struct ppp` owns three `struct proto` control protocols; `cp_table` encodes the FSM; `ppp_cp_event()` drives transitions and side effects; `ppp_rx()` parses control packets and dispatches events; defaults in `ppp_ioctl()` are `req_timeout=2`, `cr_retries=10`, `keepalive_interval=10`, `keepalive_timeout=60`.
- Dependencies: generic HDLC core, timers, SKB queueing, and PPP framing constants defined locally.
- Integration role: installs `header_ops`, sets `ARPHRD_PPP`, drives dormant state from LCP up/down, and starts IPCP/IPV6CP automatically when LCP opens.
- Risks/study notes: only a narrow subset of PPP negotiation options is accepted; unsupported options are rejected/nak’d. `tx_queue` is a global static queue, not per-device, so multi-device behavior deserves scrutiny. RX path always frees the skb and returns `NET_RX_DROP` after internal handling because packets are consumed as control traffic.

## `sources/bpf-next/drivers/net/wan/hdlc_raw.c`
- Purpose: simplest raw IP-in-HDLC protocol binding.
- Important symbols/config: `raw_type_trans()` hardwires inbound protocol to `ETH_P_IP`; `raw_ioctl()` stores `raw_hdlc_proto` settings, defaulting `ENCODING_NRZ` and `PARITY_CRC16_PR1_CCITT`.
- Dependencies: generic HDLC core only.
- Integration role: attaches a raw HDLC protocol state blob, programs the hardware line encoding/parity through `hdlc->attach`, and sets `ARPHRD_RAWHDLC`.
- Risks/study notes: receive classification is unconditional IPv4, so there is no EtherType-like demux. This is the baseline protocol implementation to compare against the richer modules.

## `sources/bpf-next/drivers/net/wan/hdlc_raw_eth.c`
- Purpose: Ethernet emulation over raw HDLC.
- Important symbols/config: `eth_tx()` pads frames to `ETH_ZLEN`; protocol ops use `eth_type_trans` for RX and a custom TX wrapper; `raw_eth_ioctl()` re-runs `ether_setup(dev)` while preserving `tx_queue_len`.
- Dependencies: generic HDLC core plus Ethernet helpers.
- Integration role: repurposes an HDLC device into an Ethernet-like netdevice, randomizes MAC with `eth_hw_addr_random()`, clears `IFF_TX_SKB_SHARING`, and leaves framing to the hardware/raw HDLC path.
- Risks/study notes: `ether_setup()` rewrites many netdevice fields, so this file relies on core comments in `hdlc.c` about later reinitialization. There is no explicit encapsulation header here; Ethernet payloads ride directly over the underlying HDLC framing.

## `sources/bpf-next/drivers/net/wan/hdlc_x25.c`
- Purpose: X.25 over HDLC using the kernel LAPB layer as the link protocol engine.
- Important symbols/config: `struct x25_state` stores config, `up` flag, RX queue, and tasklet; LAPB callbacks are `x25_connected()/x25_disconnected()/x25_data_indication()/x25_data_transmit()`; `x25_xmit()` interprets the 1-byte X.25 pseudo-header (`X25_IFACE_*`).
- Dependencies: generic HDLC core, `lapb_*` APIs, and `x25_type_trans()` from X.25 networking support.
- Integration role: on open it registers a LAPB instance and maps line settings (`dce`, `modulo`, `window`, `t1`, `t2`, `n2`) into LAPB parameters; on RX it hands frames to `lapb_data_received()`.
- Risks/study notes: the driver mixes HDLC netdevice semantics with X.25 pseudo-header semantics; headroom and `hard_header_len=0` are tuned around LAPB adding up to 3 bytes. Tasklet-based RX delivery is older deferred-work style and worth tracking if studying modernization.

## `sources/bpf-next/drivers/net/wan/ixp4xx_hss.c`
- Purpose: hardware driver for Intel IXP4xx HSS synchronous serial ports in packetized HDLC mode, including NPE firmware programming, descriptor queues, DMA, and netdevice integration.
- Important symbols/config: `struct port` holds NPE/qmgr resources, GPIOs, DMA descriptor tables, and line settings; `hss_config()` writes HSS/NPE config registers via message passing; `hss_hdlc_poll()` is the NAPI RX engine; `hss_hdlc_xmit()` maps SKBs into TX descriptors; `find_best_clock()` derives internal clock generator values.
- Dependencies: generic HDLC core, IXP4xx NPE/qmgr APIs, GPIO descriptors, platform device/OF bindings, DMA pools, NAPI.
- Integration role: exports `hdlc->attach = hss_hdlc_attach` and `hdlc->xmit = hss_hdlc_xmit`, while `hss_hdlc_ioctl()` layers sync-serial line settings over core HDLC protocol switching.
- Risks/study notes: `ixp4xx_hss_probe()` visibly allocates two HDLC netdevices (`ndev = alloc_hdlcdev(port); port->netdev = alloc_hdlcdev(port);`) but then mixes them, which looks like a serious ownership/registration bug. Queue setup/teardown is intricate and split across IRQ, NAPI, and close-drain loops. DT property strings are ABI-relevant and hard-coded here.

## `sources/bpf-next/drivers/net/wan/lapbether.c`
- Purpose: pseudo-network driver that runs LAPB/X.25 semantics over Ethernet frames (`ETH_P_DEC`), auto-creating one `lapb%d` device per Ethernet device.
- Important symbols/config: `struct lapbethdev` links the underlying Ethernet device and the pseudo X.25 netdevice; `lapbeth_rcv()` strips a 2-byte length prefix and passes data to LAPB; `lapbeth_data_transmit()` prepends the length prefix and Ethernet header; a netdevice notifier creates/destroys pseudo-devices on Ethernet events.
- Dependencies: LAPB layer, X.25 helpers, packet receive hook for `ETH_P_DEC`, NAPI, notifier chain.
- Integration role: bridges LAPB to arbitrary Ethernet hardware without HDLC hardware, using `lapb_register()` callbacks and dynamic per-underlay pseudo interfaces.
- Risks/study notes: only works in `init_net`. Underlay device type changes are blocked via `NETDEV_PRE_TYPE_CHANGE`. The custom 2-byte payload length prefix is protocol ABI and must match peer behavior.

## `sources/bpf-next/drivers/net/wan/n2.c`
- Purpose: ISA driver for SDL RISCom/N2 cards built around the Hitachi HD64570 SCA.
- Important symbols/config: `port_t`/`card_t` hold per-port and per-card state; `n2_set_iface()` programs clock routing and interface control bits; `n2_run()` parses module parameters, probes RAM/IRQ/IO, allocates HDLC ports, and initializes SCA rings via included `hd64570.c`.
- Dependencies: generic HDLC core, `hd64570.h` and inline-included `hd64570.c`, raw ISA IO/memory APIs, module parameter `hw`.
- Integration role: each enabled physical port registers as an HDLC netdevice with `hdlc->attach = sca_attach` and `hdlc->xmit = sca_xmit`; HDLC protocol selection is delegated back to `hdlc_ioctl()`.
- Risks/study notes: configuration is stringly-typed through `hw=io,irq,ram,ports[:...]`. Resource management is manual and order-sensitive. Much functionality is hidden in the included `hd64570.c`, so this file is mostly board wiring plus probe/teardown.

## `sources/bpf-next/drivers/net/wan/pc300too.c`
- Purpose: PCI driver for Cyclades PC300 synchronous serial cards using the HD64572 SCA-II.
- Important symbols/config: `pc300_set_iface()` configures per-port clocking and RSV media mode via PLX `init_ctrl`; `pc300_pci_init_one()` maps PLX/SCA/RAM BARs, resets the bridge, detects RAM, allocates ports, and initializes SCA support.
- Dependencies: generic HDLC core, PCI APIs, `hd64572.h` plus included `hd64572.c`, PLX9050 register layout.
- Integration role: board-specific PCI/resource logic around a shared SCA transport layer; each port exports an HDLC netdevice with interface ioctls for `V35`, `V24`, or `X21` depending on card type.
- Risks/study notes: card type is inferred partly from EEPROM/PLX state. TE cards are recognized but explicitly “not fully supported.” Like `n2.c`, most packet-ring logic lives in the shared included SCA file.

## `sources/bpf-next/drivers/net/wan/pci200syn.c`
- Purpose: PCI driver for Goramo PCI200SYN dual-port synchronous serial cards, also based on the HD64572 SCA-II.
- Important symbols/config: `pci200_set_iface()` selects clock routing; `pci200_pci_init_one()` validates BAR sizes, resets the PLX9052, sizes RAM, allocates IRQ, initializes both ports, and flushes SCA writes with `sca_flush()`.
- Dependencies: generic HDLC core, PCI APIs, `hd64572.h`/`hd64572.c`, PLX9052 bridge registers.
- Integration role: same pattern as PC300 but fixed to V.35/sync-serial interface semantics and a different PLX board wrapper.
- Risks/study notes: write posting is explicitly worked around with the custom `memcpy_toio` wrapper and `sca_flush()`. Resource sizing assumes a dual-port card. Again, protocol support beyond board setup is largely delegated to the shared SCA implementation.

## `sources/bpf-next/drivers/net/wan/slic_ds26522.c`
- Purpose: SPI driver that initializes a Maxim DS26522 line interface/framer for E1 mode.
- Important symbols/config: `slic_write()/slic_read()` implement bit-reversed SPI address/data format; `get_slic_product_code()` checks the chip ID; `slic_ds26522_init_configure()` performs global reset, zeroes large register ranges, and applies `ds26522_e1_spec_config()`.
- Dependencies: SPI core, register constants from the local header, bit-reversal helpers.
- Integration role: low-level board-support style initialization, not a netdevice driver by itself. Likely intended as a companion PHY/line-framer component for WAN hardware.
- Risks/study notes: `slic_ds26522_probe()` returns `ret` even when ID check fails, and `ret` is initialized to 0, so unsupported hardware may probe successfully but remain unconfigured. `g_spi` is set globally but unused in visible code. Only E1 configuration path is implemented.

## `sources/bpf-next/drivers/net/wan/slic_ds26522.h`
- Purpose: register map and bit definitions for the DS26522 framer/LIU.
- Important symbols/config: address ranges for receive/transmit framer, LIU, BERT, and global regs; mode bits for T1/E1 selection, clocks, resets, impedance, and loopback; small enums for line rate, transfer mode, and supported card type.
- Dependencies: included only by `slic_ds26522.c` in the visible subset.
- Integration role: ABI for register programming in the SPI driver; constants define the exact hardware sequencing used during init.
- Risks/study notes: the header contains both general chip definitions and some platform-ish values (`MAX_NUM_OF_CHANNELS`, board revisions). The file path comment mentions `drivers/tdm/line_ctrl`, which suggests it may have been moved or copied.

## `sources/bpf-next/drivers/net/wan/wanxl.c`
- Purpose: PCI host driver for SBE wanXL cards, loading onboard firmware, sharing descriptor/status memory with the card CPU, and exposing 1/2/4 HDLC ports.
- Important symbols/config: `struct card_status` is the shared host/card memory contract; `wanxl_puts_command()` drives PLX mailbox commands; `wanxl_intr()` handles cable, RX, and TX doorbells; `wanxl_attach()` validates supported encoding/parity; `wanxl_open()/wanxl_close()` synchronize with card firmware via doorbells and shared `STATUS_OPEN`.
- Dependencies: generic HDLC core, PCI/DMA APIs, PLX registers and ABI from `wanxl.h`, embedded firmware blob from `wanxlfw.inc`.
- Integration role: hardware backend for generic HDLC protocols; the firmware performs the actual SCC/line work while this host driver manages DMA buffers, port registration, and ioctl exposure.
- Risks/study notes: host/firmware ABI is very tight and defined by `wanxl.h` plus `wanxlfw.S`; any layout change requires coordinated rebuild. DMA mask handling is unusual: coherent DMA is temporarily constrained to 28 bits for firmware-visible shared memory, then restored to 32 bits for packet DMA.

## `sources/bpf-next/drivers/net/wan/wanxl.h`
- Purpose: shared host/firmware ABI and hardware register definitions for wanXL.
- Important symbols/config: doorbell bit numbers, mailbox offsets, cable-status encodings, queue sizes, `BUFFER_LENGTH`, and shared descriptor/status structs `desc_t` and `port_status_t`.
- Dependencies: consumed by both `wanxl.c` and `wanxlfw.S`.
- Integration role: this file is the binary contract between the Linux driver and the board firmware. Fields like `STATUS_TX_DESCS` offsets and packed descriptor semantics are firmware-visible.
- Risks/study notes: comments explicitly say firmware must be rebuilt if certain constants change. `allowed` alignment/layout assumptions matter because the firmware accesses struct fields by offset, not by C type names.

## `sources/bpf-next/drivers/net/wan/wanxlfw.S`
- Purpose: 68k/QUICC firmware running on the wanXL board, handling SCC setup, RX/TX descriptor processing, cable sensing, and PLX doorbell/DMA coordination.
- Important symbols/config: `_start/init` installs vectors and initializes CPM/PLX; `main` reacts to accumulated `channel_stats`; `open_port`, `close_port`, `tx`, `rx`, and `tx_end` implement the port state machine; optional PLX-DMA-based `memcpy_from_pci`/`memcpy_to_pci` support is controlled by `QUICC_MEMCPY_USES_PLX`.
- Dependencies: hardware register map of the QUICC/PLX, constants from `wanxl.h`, and host-populated shared status addresses.
- Integration role: this is the runtime peer of `wanxl.c`; the host uploads it into onboard RAM and then communicates only through mailboxes, doorbells, shared descriptors, and status fields.
- Risks/study notes: firmware-visible ABI offsets like `STATUS_*` and buffer addresses are hard-coded. Cable/status polling is driven partly by a 1 Hz PIT timer. Understanding host behavior requires reading this together with `wanxl.c` and `wanxl.h`, not in isolation.

## `sources/bpf-next/drivers/net/wireguard/Makefile`
- Purpose: build definition for the WireGuard kernel module.
- Important symbols/config: `ccflags-y` injects `pr_fmt`; `CONFIG_WIREGUARD_DEBUG` adds `-DDEBUG`; `wireguard-y` lists all constituent objects, including generated netlink code.
- Dependencies: Kbuild object aggregation and the generated `generated/netlink.o`.
- Integration role: ties the module together and controls whether selftests/debug code in sources gated by `DEBUG` are compiled.
- Risks/study notes: `allowedips.c` includes a selftest source directly, so `DEBUG` materially changes object contents rather than just logging.

## `sources/bpf-next/drivers/net/wireguard/allowedips.c`
- Purpose: RCU-protected prefix trie for WireGuard AllowedIPs lookups and updates for both IPv4 and IPv6.
- Important symbols/config: `struct allowedips_node` storage comes from `node_cache`; `swap_endian()` converts network byte order into the trie’s lookup-friendly representation; `find_node()` performs longest-prefix match; `add()` and `remove_node()` mutate the trie under an external mutex while readers use RCU; `wg_allowedips_lookup_{src,dst}()` return strong peer refs.
- Dependencies: `allowedips.h`, peer refcount helpers, RCU, slab cache, IPv4/IPv6 header helpers.
- Integration role: core routing/authorization structure mapping IP prefixes to peers, used on both ingress and egress packet path.
- Risks/study notes: mutation relies on packed parent-pointer low bits (`parent_bit_packed`) and on `struct allowedips` being 4-byte aligned even on m68k. Endianness handling is nontrivial and essential for correct trie ordering. The design supports exact replacement of peer ownership on duplicate CIDR insertion.

## `sources/bpf-next/drivers/net/wireguard/allowedips.h`
- Purpose: public interface and layout definitions for the AllowedIPs trie.
- Important symbols/config: `struct allowedips_node` stores peer pointer, two child pointers, precomputed bit offsets, key bytes, and either `peer_list` linkage or RCU head; `struct allowedips` keeps separate IPv4/IPv6 roots and a mutation sequence counter.
- Dependencies: Linux IP/IPv6 types, mutexes, and `struct wg_peer`.
- Integration role: shared contract for AllowedIPs operations used by the rest of WireGuard.
- Risks/study notes: the alignment comment on `struct allowedips` is important: the implementation steals low pointer bits for metadata. Callers must provide the external mutex for all mutating operations.

## `sources/bpf-next/drivers/net/wireguard/cookie.c`
- Purpose: WireGuard MAC1/MAC2 cookie system for DoS mitigation, including cookie generation, validation, and encrypted cookie reply handling.
- Important symbols/config: `wg_cookie_checker_precompute_*()` derives static keyed hashes from public keys and fixed labels; `wg_cookie_validate_packet()` verifies MAC1, optionally MAC2, and ratelimits; `make_cookie()` binds the cookie to source IP and UDP source port plus a rotating secret; `wg_cookie_message_create()/consume()` implement encrypted cookie exchange with XChaCha20-Poly1305.
- Dependencies: BLAKE2s, XChaCha20-Poly1305, ratelimiter, message structs, peer/index helpers, IPv4/IPv6/UDP header access.
- Integration role: sits on the handshake path, protecting expensive cryptographic processing by requiring valid cookies under load.
- Risks/study notes: secret rotation is lazy and protected by `secret_lock`; peer cookie state uses its own RW semaphore. Validation result has four states, separating MAC failure, missing cookie, ratelimited cookie, and accepted cookie. Source address/port binding means NAT/endpoint changes naturally invalidate old cookies.

## `sources/bpf-next/drivers/net/wireguard/cookie.h`
- Purpose: declarations and state structs for the cookie subsystem.
- Important symbols/config: `struct cookie_checker` stores the rotating device secret and precomputed device keys; `struct cookie` stores a peer’s latest cookie, last sent MAC1, decryption keys, validity flag, and birthdate; `enum cookie_mac_state` exposes validation outcomes.
- Dependencies: `messages.h`, rwsems, and forward declarations of `wg_peer`/`wg_device`.
- Integration role: shared interface between handshake/message processing code and the cookie subsystem.
- Risks/study notes: lifecycle matters: `wg_cookie_checker_precompute_device_keys()` depends on the device static identity already being present, while peer precompute depends on remote static key availability.
