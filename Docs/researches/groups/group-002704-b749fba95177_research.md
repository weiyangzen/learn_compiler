## `sources/bpf-next/drivers/net/ppp/pppoe.c`
- Purpose: PPPoE session/discovery socket implementation for `PF_PPPOX`/`PX_PROTO_OE`, including socket lifecycle, Ethernet packet RX/TX, per-net session lookup, and `/proc/net/pppoe` reporting.
- Important symbols/configuration: `PPPOE_HASH_BITS/SIZE`, per-net `struct pppoe_net`, tuple matching via `(sid, remote MAC, ifindex)`, packet handlers `pppoe_rcv` and `pppoe_disc_rcv`, socket ops `pppoe_ops`, channel ops `pppoe_chan_ops`, module init via `register_pppox_proto`, `dev_add_pack`, and netdevice notifier registration.
- Dependencies: PPP generic channel APIs (`ppp_register_net_channel`, `ppp_input`, `pppox_unbind_sock`), packet layer (`struct packet_type` for `ETH_P_PPP_SES` and `ETH_P_PPP_DISC`), net namespaces/pernet ops, RCU and spinlocks, procfs/seq_file, and device references via `dev_get_by_name`/`dev_put`.
- Integration role: Sits above the generic PPPoX family in `pppox.c`; userspace creates/connects PPPoE sockets, this file binds them to a netdevice and session tuple, receives PPPoE frames from Ethernet, and exposes a PPP channel for the PPP core.
- Risks/study notes: Concurrency is the main complexity: lookup tables are RCU-walked but mutated under `hash_lock`, and device teardown deliberately drops/reacquires locks in `pppoe_flush_dev`. `pppoe_disc_rcv` only handles PADT and schedules deferred unbind work. TX paths intentionally ignore `dev_queue_xmit()` result and free/drop SKBs themselves. `pppoe_ops.ioctl` points to generic `pppox_ioctl`, while protocol-specific ioctls are reached through `pppoe_proto.ioctl`.

## `sources/bpf-next/drivers/net/ppp/pppox.c`
- Purpose: Generic PPPoX socket-family dispatcher and shared helpers for PPPoE/PPTP-style protocols.
- Important symbols/configuration: Global `pppox_protos[PX_MAX_PROTO + 1]`, protocol registration via `register_pppox_proto`/`unregister_pppox_proto`, shared teardown helper `pppox_unbind_sock`, ioctl entry `pppox_ioctl`, family create hook `pppox_create`, and `net_proto_family pppox_proto_family`.
- Dependencies: Socket core (`sock_register`, `sock_unregister`, `sk_alloc` users in subprotocols), module autoloading via `request_module`, PPP channel core (`ppp_unregister_channel`, `ppp_channel_index`), and `if_pppox.h` protocol numbering/state bits.
- Integration role: Central registry layer; protocol drivers such as PPPoE and PPTP plug in a `struct pppox_proto` with `.create`/`.ioctl`, and this file routes socket creation and generic `PPPIOCGCHAN` handling to them.
- Risks/study notes: `pppox_ioctl` indexes `pppox_protos[sk->sk_protocol]` without its own NULL check in the default branch, so correctness depends on protocol sockets only existing after successful protocol registration/create. `pppox_unbind_sock` sets `PPPOX_DEAD` after unregistering the PPP channel, which protocol drivers rely on during release paths.

## `sources/bpf-next/drivers/net/ppp/pptp.c`
- Purpose: PPTP transport for PPPoX sockets, implementing GRE encapsulation/decapsulation, call-ID channel mapping, PPP channel hookup, and GRE protocol registration.
- Important symbols/configuration: Global call-ID tables `callid_bitmap` and `callid_sock`, channel lookup/add/delete helpers, routing helper `pptp_route_output`, PPP TX/RX paths `pptp_xmit` and `pptp_rcv_core`, GRE ingress handler `pptp_rcv`, socket ops `pptp_ops`, PPP channel ops `pptp_chan_ops`, and module init via `gre_add_protocol` plus `register_pppox_proto(PX_PROTO_PPTP, ...)`.
- Dependencies: PPP channel core, PPPoX generic layer, IPv4 routing/output, GRE/PPTP header helpers from `net/gre.h` and `net/pptp.h`, RCU and bitmap APIs, and security flow classification.
- Integration role: Provides the `PX_PROTO_PPTP` backend under PPPoX. Sockets bind a source call ID/address, connect a destination call ID/address, then exchange PPP frames through GRE over IPv4.
- Risks/study notes: State is split between socket flags (`PPPOX_BOUND`, `PPPOX_CONNECTED`, `PPPOX_DEAD`) and global call-ID tables, so release/destruct paths carefully do `del_chan` plus `synchronize_rcu`. RX accepts limited out-of-order traffic for LCP echo frames. TX modifies PPP payload framing based on `SC_COMP_PROT` and `SC_COMP_AC`, so PPP flag handling materially changes wire format.

## `sources/bpf-next/drivers/net/pse-pd/Kconfig`
- Purpose: Kconfig menu for Ethernet Power Sourcing Equipment support and specific PSE controller drivers.
- Important symbols/configuration: Top-level `PSE_CONTROLLER` depends on `REGULATOR`; child tristates are `PSE_REGULATOR`, `PSE_PD692X0`, `PSE_SI3474`, and `PSE_TPS23881`. `PSE_PD692X0` selects `FW_LOADER` and `FW_UPLOAD`.
- Dependencies: Common dependency is regulator support; I2C is required for the hardware controller drivers.
- Integration role: Controls compilation of the PSE framework/core and concrete drivers in this directory.
- Risks/study notes: The menu text is explicit that this is framework-level support; PD692x0’s firmware-update capability is reflected here by selecting firmware infrastructure, which is a useful clue when reading `pd692x0.c`.

## `sources/bpf-next/drivers/net/pse-pd/Makefile`
- Purpose: Build wiring for the PSE subsystem and controller drivers.
- Important symbols/configuration: `pse_core.o` is built with `CONFIG_PSE_CONTROLLER`; individual controller objects are gated by their own configs.
- Dependencies: Mirrors the Kconfig symbols directly.
- Integration role: Shows that the framework core is a separate object from controller implementations, and that each controller driver is independently loadable.
- Risks/study notes: `pse_core.o` is only built when the top-level framework is enabled, so driver objects rely on that symbol relationship rather than selecting it themselves.

## `sources/bpf-next/drivers/net/pse-pd/pd692x0.c`
- Purpose: I2C driver for Microchip PD692x0 PoE PSE controllers, covering runtime control, device-tree PI/manager mapping, regulator-backed manager budgeting, and firmware upload/update.
- Important symbols/configuration: `struct pd692x0_priv`, message protocol structs/templates (`pd692x0_msg`, `pd692x0_msg_template_list`), firmware state machine `enum pd692x0_fw_state`, controller ops `pd692x0_ops`, class/power tables, DT manager/port parsing helpers, and firmware upload callbacks `pd692x0_fw_ops`.
- Dependencies: I2C raw send/recv, Linux PSE core (`pse_controller_dev`/ops), regulator framework for manager supplies and power budgets, firmware upload API, OF parsing, and ethtool Clause 33 enums for admin/power/ext-state reporting.
- Integration role: Registers a Clause 33 PSE controller with up to 48 PIs, maps logical PIs to hardware managers/ports from DT, programs controller-side matrices/budgets, and exposes firmware maintenance through the generic firmware upload API.
- Risks/study notes: This file mixes several concerns: protocol transport, provisioning, budget management, and firmware flashing. Communication-loss recovery can sleep for long periods and even reset the controller. Many operations are blocked if `fw_state` is not usable. Matrix/power-budget setup depends heavily on DT ordering constraints (`manager`/`port` `reg` values must be dense and ordered), and configuration persistence is tracked through a “user byte” convention.

## `sources/bpf-next/drivers/net/pse-pd/pse_core.c`
- Purpose: Common Ethernet PSE framework that turns controller callbacks into regulators, PSE controls, power-domain budgeting, IRQ-driven notifications, and ethtool-facing control/status operations.
- Important symbols/configuration: Core objects `struct pse_control` and `struct pse_power_domain`, controller registration APIs `pse_controller_register`/`devm_pse_controller_register`, regulator ops `pse_pi_ops`, software power-control logic (`pse_pw_d_is_sw_pw_control`, `_pse_pi_delivery_power_sw_pw_ctrl`), IRQ helper `devm_pse_irq_helper`, and exported ethtool helpers `pse_ethtool_get_status`, `pse_ethtool_set_config`, `pse_ethtool_set_pw_limit`, `pse_ethtool_set_prio`.
- Dependencies: Device tree parsing for PSE PI/pairset topology, regulator framework, ethtool/netlink notification APIs, PHY attachment tracking, xarray for power-domain IDs, kfifo/workqueue for deferred notifications, and controller-supplied `pse_controller_ops`.
- Integration role: This is the subsystem glue. Hardware drivers provide PI-level callbacks; the core registers one regulator per PI, groups PIs into shared power domains by parent supply, manages software/static/dynamic budget policies, and exposes controls to other kernel subsystems and userspace.
- Risks/study notes: Power-budget behavior is the key design point. Static policy may forcibly disable lower-priority PIs to satisfy a new request; disabled/dynamic modes can switch to software-managed enable flow if IRQ reporting exists. There is substantial state duplication between hardware state and `admin_state_enabled`/`isr_pd_detected`, so studying enable/disable/IRQ paths together is important. `__pse_pw_d_release` unlocks `pse_pw_d_mutex` itself via `kref_put_mutex`, which is subtle but intentional.

## `sources/bpf-next/drivers/net/pse-pd/pse_regulator.c`
- Purpose: Minimal PSE controller driver that wraps a single regulator as a PoDL PSE without auto-classification.
- Important symbols/configuration: `struct pse_reg_priv`, controller ops `pse_reg_ops`, and `pse_reg_probe` which acquires a `"pse"` regulator and registers a `pse_controller_dev` with `ETHTOOL_PSE_PODL`.
- Dependencies: Platform driver model, OF matching (`"podl-pse-regulator"`), regulator consumer APIs, and the shared PSE core.
- Integration role: Acts as the simplest backend for the framework: one logical PSE line whose enabled state directly mirrors a regulator.
- Risks/study notes: There is no IRQ/event logic, no power budgeting, and no power measurement. Admin state is cached in software and power status is derived from `regulator_is_enabled()`, so this is a straightforward reference implementation for the framework API surface.

## `sources/bpf-next/drivers/net/pse-pd/si3474.c`
- Purpose: Skyworks Si3474 PoE PSE controller driver, modeling the dual-I2C-address chip as one logical PSE controller with 4-pair-only PI support.
- Important symbols/configuration: `struct si3474_priv` with `client[2]`, PI/channel mapping via `struct si3474_pi_desc`, helpers `si3474_get_chan_client` and `si3474_get_of_channels`, and controller ops `si3474_ops` for admin/power state, enable/disable, voltage, and actual power.
- Dependencies: I2C SMBus register access, OF-based pairset/channel mapping, and the PSE core. The probe also creates a secondary ancillary I2C client for the second quad.
- Integration role: Presents the package as one Clause 33 controller with 8 logical lines, routing register access to quad 0 or quad 1 depending on mapped channels.
- Risks/study notes: The code assumes 4-pair configurations only and rejects PIs missing a second pairset. Admin/power status are inferred from quad-local status registers using channel bitmaps. The chip-wide/shared-resource model is handled entirely in the primary probe path, so the secondary client is intentionally not an independent driver instance.

## `sources/bpf-next/drivers/net/pse-pd/tps23881.c`
- Purpose: TI TPS23881/TPS23881B PoE PSE controller driver with PI/channel matrix programming, power limit control, IRQ event translation, and optional SRAM/parity firmware loading.
- Important symbols/configuration: Large register map constants, `struct tps23881_priv` and `struct tps23881_port_desc`, matrix helpers (`tps23881_match_port_matrix`, `tps23881_sort_port_matrix`, `tps23881_write_port_matrix`), controller ops `tps23881_ops`, firmware metadata `tps23881_info[]`, SRAM flashing helpers, and IRQ integration through `tps23881_irq_handler` plus `devm_pse_irq_helper`.
- Dependencies: I2C SMBus access, GPIO reset, firmware loader, device tree for channel topology, PSE core, and Clause 33 event enums.
- Integration role: Registers a Clause 33 PSE controller with static budget strategy, configures chip-specific logical-to-hardware channel mapping, optionally loads firmware blobs, and converts hardware interrupt/event registers into generic PSE notifications.
- Risks/study notes: This driver is matrix-heavy and policy-heavy. 4-pair ports must stay within the same 4-channel group and are remapped to consecutive logical channels before writing hardware state. Some fault paths require reprogramming power policy because hardware resets related registers. IRQ handling loops until the interrupt register clears, with a retry cap to avoid hanging forever.

## `sources/bpf-next/drivers/net/rionet.c`
- Purpose: Ethernet-over-RapidIO network driver using RapidIO message mailboxes and doorbells as the transport.
- Important symbols/configuration: Global per-mport `nets[RIONET_MAX_NETS]`, private runtime `struct rionet_private`, peer tracking `struct rionet_peer`, ring sizing via `CONFIG_RIONET_TX_SIZE`/`CONFIG_RIONET_RX_SIZE`, join/leave doorbells, RX/TX ring handlers, and the `subsys_interface`/`class_interface` hooks for RapidIO device and master-port lifecycle.
- Dependencies: RapidIO core APIs for inbound/outbound messages and doorbells, Linux netdevice/ethernet APIs, reboot notifier, and config-sized TX/RX rings.
- Integration role: Creates one Ethernet netdev per capable RapidIO master port, discovers capable remote peers on the RapidIO bus, tracks active peers via doorbells, and transports Ethernet frames through RapidIO messaging.
- Risks/study notes: Active-peer membership is dynamic and split across a peer list and an `active[destid]` array. Multicast duplicates the same SKB across all active peers by incrementing the SKB refcount. RX assumes fixed `RIO_MAX_MSG_SIZE` messages. Shutdown/remove paths explicitly send leave doorbells and tear down peer resources to avoid stale active entries.

## `sources/bpf-next/drivers/net/slip/Kconfig`
- Purpose: Kconfig definitions for SLIP, compressed SLIP support, smart keepalive/linefill, and six-bit SLIP encoding.
- Important symbols/configuration: `SLIP`, helper `SLHC`, optional `SLIP_COMPRESSED` selecting `SLHC`, plus `SLIP_SMART` and `SLIP_MODE_SLIP6`.
- Dependencies: `SLIP` depends on `TTY`; compression depends on `SLHC`.
- Integration role: Controls whether the serial-line networking driver and its header-compression helper are built.
- Risks/study notes: The text makes clear that `SLHC` is an internal helper symbol and that compressed SLIP is independent of raw SLIP data compression; it only compresses TCP/IP headers.

## `sources/bpf-next/drivers/net/slip/Makefile`
- Purpose: Build mapping for SLIP and SLHC objects.
- Important symbols/configuration: `obj-$(CONFIG_SLIP) += slip.o` and `obj-$(CONFIG_SLHC) += slhc.o`.
- Dependencies: Directly follows the Kconfig symbols.
- Integration role: Shows `slhc.o` is reusable and separately gated from the main SLIP driver.
- Risks/study notes: The separate `SLHC` object explains why `slhc.c` exports symbols rather than staying private to `slip.o`.

## `sources/bpf-next/drivers/net/slip/slhc.c`
- Purpose: Van Jacobson TCP/IP header compression and decompression helper used by SLIP/PPP-style low-speed serial links.
- Important symbols/configuration: Allocation/free APIs `slhc_init`/`slhc_free`, core algorithms `slhc_compress`, `slhc_uncompress`, `slhc_remember`, `slhc_toss`, internal state arrays `rstate`/`tstate`, and encode/decode helpers for compact delta representation.
- Dependencies: Under `CONFIG_INET`, depends on IPv4/TCP header structures, checksum helpers, skb-related headers, and `net/slhc_vj.h`; without `CONFIG_INET`, stub functions log and fail.
- Integration role: Pure helper module: callers maintain a `struct slcompress`, feed outgoing IP/TCP packets for compression, incoming compressed/uncompressed packets for state tracking, and consume exported symbols from other serial-link drivers.
- Risks/study notes: The code is stateful and fragile by design: receiver state can enter `SLF_TOSS` after errors and requires an explicit-index uncompressed packet to recover. Compression only applies to specific TCP ACK traffic patterns and falls back to uncompressed when options/control bits or unexpected header changes appear. Buffer-boundary checks in `decode`/`pull16` and runt/header validation in `slhc_remember`/`slhc_uncompress` are the key safety logic to study.
