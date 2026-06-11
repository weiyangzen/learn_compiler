## `sources/bpf-next/net/packet/af_packet.c`
Purpose: core `AF_PACKET` implementation for raw/datagram packet sockets, including classic queued receive/send paths, mmap ring buffers (`TPACKET_V1/V2/V3`), fanout groups, multicast membership, bind/unbind, socket options, polling, and module/netns lifecycle.

Important symbols/configuration:
- `packet_create()`, `packet_release()`, `packet_bind()`, `packet_sendmsg()`, `packet_recvmsg()` implement the socket family entrypoints.
- `packet_rcv()` is the normal queued receive path; `tpacket_rcv()` is the mmap-ring receive path selected when `rx_ring.pg_vec` exists.
- Ring/mmap logic centers on `packet_set_ring()`, `packet_mmap()`, `packet_current_frame()`, and V3 block helpers such as `init_prb_bdqc()`, `prb_open_block()`, `prb_retire_current_block()`.
- Transmission splits between normal `packet_snd()` and ring-based `tpacket_snd()`, both feeding `packet_xmit()`, which optionally bypasses qdisc via `PACKET_SOCK_QDISC_BYPASS`.
- Fanout logic is global through `fanout_list`/`fanout_mutex`; `packet_rcv_fanout()` dispatches via hash/LB/CPU/random/QM/rollover/BPF modes.
- Socket options in `packet_setsockopt()`/`packet_getsockopt()` expose ring setup, versioning, auxdata, fanout, timestamping, vnet headers, loss mode, qdisc bypass, and TX offset semantics.

Dependencies:
- Heavy use of core net stack types: `sk_buff`, `net_device`, `packet_type`, socket queues, netdevice notifiers, rtnetlink, procfs, RCU, hrtimers, BPF filter programs, VLAN helpers, virtio-net helpers, and optional netfilter egress hooks.
- Includes local layout definitions from `internal.h`.

Integration role:
- This is the subsystem hub for `PF_PACKET`; `packet_proto`, `packet_family_ops`, per-net init, and `packet_netdev_notifier` register the family and keep sockets synchronized with device state.
- `diag.c` inspects the live `packet_sock` state defined and mutated here.

Risks:
- Concurrency is dense: `bind_lock`, `pg_vec_lock`, queue locks, RCU, and memory barriers (`smp_*`, `READ_ONCE/WRITE_ONCE`) are all correctness-critical.
- Ring-buffer ownership/status transitions are architecture-sensitive because of explicit dcache flushes and mmap’d userspace visibility.
- Several ABI constraints are baked in (`TPACKET` header sizes, status bits, vnet header sizes, fanout flags); regressions here break userspace packet capture/injection tools.
- `TPACKET_V3` timer/block retirement and freeze/thaw logic is subtle and easy to mis-handle under backpressure.

Study notes:
- Read in layers: socket lifecycle, normal RX/TX, mmap RX/TX, then fanout and ancillary features.
- Track the split between `SOCK_RAW` vs `SOCK_DGRAM`, and `TPACKET_V1/V2` vs `V3`; many branches exist only to preserve userspace ABI semantics.
- The comments at the top about link-layer header visibility are central to understanding header push/pull behavior.

## `sources/bpf-next/net/packet/diag.c`
Purpose: exposes `AF_PACKET` socket state through `SOCK_DIAG` netlink dumps.

Important symbols/configuration:
- `pdiag_put_info()`, `pdiag_put_mclist()`, `pdiag_put_rings_cfg()`, `pdiag_put_fanout()` serialize packet-socket-specific attributes.
- `sk_diag_fill()` builds one `packet_diag_msg` plus optional nested attrs keyed by `req->pdiag_show`.
- `packet_diag_dump()` walks `net->packet.sklist` and emits multi-part dump responses.
- `packet_diag_handler` registers the AF_PACKET diag family handler.

Dependencies:
- Uses `struct packet_sock` internals from `internal.h`, plus generic sock-diag helpers (`sock_diag_put_meminfo`, `sock_diag_put_filterinfo`).

Integration role:
- Read-only introspection layer over the state maintained in `af_packet.c`.
- Honors capability checks for filter disclosure via `may_report_filterinfo`.

Risks:
- Dump paths must stay in sync with `packet_sock` layout and option semantics.
- `pdiag_put_mclist()` takes `rtnl_lock()` while walking the per-socket multicast list; ordering changes elsewhere could matter.

Study notes:
- Useful as a compact map of which `packet_sock` fields are externally observable and therefore ABI-relevant.

## `sources/bpf-next/net/packet/internal.h`
Purpose: private shared definitions for the packet-socket subsystem.

Important symbols/configuration:
- `struct packet_sock` extends `struct sock` with fanout, RX/TX ring state, bind state, mmap/accounting, timestamp/ring config, cached device, and drop counters.
- `struct packet_ring_buffer` unifies V1/V2 frame rings and V3 block rings via a union of `rx_owner_map` and `prb_bdqc`.
- `struct tpacket_kbdq_core` holds V3 block-queue runtime state, including timer, active block, offsets, and fill lock.
- `struct packet_fanout` and `struct packet_rollover` define multi-socket delivery groups and rollover accounting.
- `packet_sock_flag_set()` / `packet_sock_flag()` manage `PACKET_SOCK_*` feature bits.

Dependencies:
- Relies on kernel socket/net types and `union tpacket_stats_u` / `enum tpacket_versions` from public packet headers.

Integration role:
- Shared contract between `af_packet.c` and `diag.c`; layout stability matters to in-tree consumers, and behavior of many helper macros depends on these exact fields.

Risks:
- `packet_sock` field ordering includes cacheline annotations and first-member `struct sock`; accidental changes can affect performance or correctness.
- The `packet_ring_buffer` union makes version-specific assumptions explicit; misuse across V1/V2/V3 codepaths would be dangerous.

Study notes:
- Start here before reading `af_packet.c`; it names the major moving parts and flags.

## `sources/bpf-next/net/phonet/Kconfig`
Purpose: build-time enablement for the Phonet protocol family.

Important symbols/configuration:
- `config PHONET` is `tristate`, producing module `phonet` when built modular.
- Help text scopes the feature to Nokia/Phonet modem communication.

Dependencies:
- No explicit dependencies in this file; selection is user-driven.

Integration role:
- Gates compilation of the `net/phonet` objects listed in the directory `Makefile`.

Risks:
- None in code terms; this is purely configuration.

Study notes:
- Useful for understanding intended deployment and module naming.

## `sources/bpf-next/net/phonet/Makefile`
Purpose: object composition for the Phonet subsystem.

Important symbols/configuration:
- `obj-$(CONFIG_PHONET) += phonet.o pn_pep.o`
- `phonet-y` aggregates device, netlink, socket, datagram, sysctl, and family-core files.
- `pn_pep-y` builds pipe endpoint support from `pep.o` and `pep-gprs.o`.

Dependencies:
- Tied directly to `CONFIG_PHONET`.

Integration role:
- Shows the subsystem split: core family/socket/device logic in `phonet.o`; pipe endpoint support in `pn_pep.o`.

Risks:
- Build linkage reveals that PEP/GPRS support is not a separate config knob here.

Study notes:
- Good quick map of the subsystem structure.

## `sources/bpf-next/net/phonet/af_phonet.c`
Purpose: main `PF_PHONET` family implementation, protocol registration table, wire-header ops, transmit helper paths, receive demux/routing, and module lifecycle.

Important symbols/configuration:
- `proto_tab[]`, `phonet_proto_register()`, `phonet_proto_unregister()` provide per-protocol registration under the family.
- `pn_socket_create()` resolves protocol handlers, including module autoload via `request_module`.
- `phonet_header_ops` defines 1-byte media header create/parse helpers for Phonet devices.
- `pn_send()`, `pn_raw_send()`, `pn_skb_send()` build/send Phonet frames.
- `phonet_rcv()` validates the wire header, delivers broadcast/resource/object-routed traffic locally, or forwards via `phonet_route_output()`.
- `phonet_init()` / `phonet_exit()` register the family, packet type handler, sysctl, and device support.

Dependencies:
- Depends on Phonet socket/device helpers from `net/phonet/*`, packet receive registration (`dev_add_pack`), and Phonet header/message structs from public headers.

Integration role:
- Family-level orchestrator tying together device addressing/routing (`pn_dev.c`), socket lookup (`socket.c`), datagram (`datagram.c`), and pipe endpoint (`pep.c`) protocols.

Risks:
- Routing vs local-delivery logic depends on current device/address tables; races are explicitly acknowledged in comments.
- `phonet_rcv()` both consumes and forwards packets, so skb shape/headroom assumptions are important.

Study notes:
- Read this after `pn_dev.c` and `socket.c`; it makes more sense once address lookup and socket hashing are understood.

## `sources/bpf-next/net/phonet/datagram.c`
Purpose: datagram (`PN_PROTO_PHONET`) socket protocol implementation for Phonet/ISI traffic.

Important symbols/configuration:
- `pn_proto` wires socket operations: close, ioctl, init, sendmsg, recvmsg, backlog receive, hash/unhash, port allocation.
- `pn_sendmsg()` allocates an skb, copies payload, and hands off to `pn_skb_send()`.
- `pn_recvmsg()` dequeues and copies one datagram, returning source `sockaddr_pn`.
- `pn_ioctl()` supports queue-length query and resource bind/unbind ioctls (`SIOCPNADDRESOURCE`, `SIOCPNDELRESOURCE`).
- `isi_register()` / `isi_unregister()` register the datagram protocol under `PN_PROTO_PHONET`.

Dependencies:
- Uses generic Phonet socket helpers from `socket.c` and transmit helper `pn_skb_send()` from `af_phonet.c`.

Integration role:
- Implements the default Phonet datagram transport selected by `pn_socket_create()` when `SOCK_DGRAM` uses protocol `0`.

Risks:
- Minimal logic here; most correctness depends on shared Phonet send/receive and socket hashing code.
- Resource ioctl behavior is namespace/capability-sensitive through underlying helpers.

Study notes:
- This is the simplest Phonet protocol file and a good entry point before reading `pep.c`.

## `sources/bpf-next/net/phonet/pep-gprs.c`
Purpose: bridges a Phonet pipe endpoint socket to a synthetic network device for GPRS/IP carriage.

Important symbols/configuration:
- `struct gprs_dev` stores the attached socket, old callbacks, and created `net_device`.
- `gprs_recv()` turns incoming pipe payloads into `ETH_P_IP`/`ETH_P_IPV6` traffic, with a frag-list workaround for misaligned payloads.
- `gprs_xmit()` sends IP packets out through `pep_write()`.
- `gprs_setup()` configures the netdevice as `ARPHRD_PHONET_PIPE`, point-to-point, no L2 header, MTU-limited.
- `gprs_attach()` allocates/registers the netdevice and hijacks socket callbacks.
- `gprs_detach()` restores socket callbacks and unregisters the device.

Dependencies:
- Relies on PEP helpers (`pep_read`, `pep_write`, `pep_writeable`) from `pep.c` and standard netdevice APIs.

Integration role:
- Optional encapsulation mode enabled from `pep.c` via `PNPIPE_ENCAP`, effectively exposing a Phonet pipe as an IP-capable link.

Risks:
- Callback replacement on a live socket is invasive; attach/detach state ordering matters.
- RX path rewrites fragment layout to avoid copies; skb accounting and nesting assumptions are delicate.
- TX queue wake/stop behavior is tied directly to PEP flow-control signals.

Study notes:
- Focus on the socket-callback interposition pattern and the zero-copy-ish frag-list handling.

## `sources/bpf-next/net/phonet/pep.c`
Purpose: full Phonet pipe endpoint protocol (`PN_PROTO_PIPE`) with connection setup, control messaging, flow control, queued data/control receive paths, optional GPRS attachment, and socket ops.

Important symbols/configuration:
- `pep_alloc_skb()`, `pep_reply()`, `pep_indicate()`, `pipe_handler_request()` build PEP protocol messages.
- Connection/control state is encoded on `sk_state` with TCP state constants; comments document the mapping.
- `pipe_do_rcv()` handles established/passive endpoint traffic; `pipe_handler_do_rcv()` handles active connector responses/data.
- `pep_sock_accept()`, `pep_sock_connect()`, `pep_sock_enable()` implement connection establishment.
- Flow control uses `tx_fc`, `rx_fc`, `tx_credits`, `rx_credits`, with helpers `pipe_grant_credits()`, `pipe_rcv_status()`, `pipe_start_flow_control()`.
- `pep_setsockopt()` / `pep_getsockopt()` expose PEP handle, init state, and GPRS encapsulation (`PNPIPE_ENCAP`).
- `pep_sendmsg()` / `pep_recvmsg()` enforce message boundaries and PEP-specific blocking/credit semantics.

Dependencies:
- Uses Phonet core send helper `pn_skb_send()`, generic socket lookup/hash helpers from `socket.c`, and GPRS bridge support in `pep-gprs.c`.

Integration role:
- Provides the `SOCK_SEQPACKET` Phonet transport; registered as `PN_PROTO_PIPE`.
- Bridges between userspace sockets and Phonet control/data frames, and optionally to a netdevice.

Risks:
- State machine is nontrivial and overloaded onto TCP constants; transitions are easy to misread.
- Credit-based flow control influences blocking send semantics and callback wakeups.
- Accept path creates child sockets manually and links them into listener-owned hash lists; lifetime/unhash interactions are subtle.

Study notes:
- Read the top comment mapping `sk_state` first.
- Separate “active connector” vs “listening/accepted endpoint” paths; the file mixes both.
- The ctrlreq queue and `MSG_OOB` handling are special-case behavior worth tracing carefully.

## `sources/bpf-next/net/phonet/pn_dev.c`
Purpose: per-netns Phonet device/address/route registry, plus device-event handling and proc/net registration.

Important symbols/configuration:
- `struct phonet_net` contains `pndevs` and a 64-entry route table.
- `phonet_device_get()`, `phonet_address_add()`, `phonet_address_del()`, `phonet_address_get()`, `phonet_address_lookup()` manage device-local addresses.
- `phonet_route_add()`, `phonet_route_del()`, `phonet_route_get_rcu()`, `phonet_route_output()` manage 6-bit destination routes.
- `phonet_device_autoconf()` invokes device private ioctl `SIOCPNGAUTOCONF`.
- `phonet_device_notify()` reacts to register/unregister events; unregister also purges routes.
- `phonet_device_init()` / `phonet_device_exit()` wire per-net state, proc entries, rtnetlink registration, and netdevice notifier registration.

Dependencies:
- Uses `pn_netlink.c` notification helpers and Phonet proc seq ops from `socket.c`.

Integration role:
- This is the authoritative address and route database for the whole Phonet stack; transmit and receive paths query it constantly.

Risks:
- Address bitmap logic uses `addr >> 2`, reflecting 6-bit address semantics; callers must already validate low bits.
- Lifetime is split across RCU, list locks, route locks, and external `dev_put()` responsibilities.

Study notes:
- The route table is intentionally tiny and indexed by 6-bit Phonet address space, which simplifies many later lookups.

## `sources/bpf-next/net/phonet/pn_netlink.c`
Purpose: rtnetlink control plane for Phonet interface addresses and routes, plus notifications and dump handlers.

Important symbols/configuration:
- `phonet_address_notify()` / `rtm_phonet_notify()` emit multicast rtnetlink updates.
- `addr_doit()` handles `RTM_NEWADDR/DELADDR`; `getaddr_dumpit()` enumerates configured device addresses.
- `route_doit()` handles `RTM_NEWROUTE/DELROUTE`; `route_dumpit()` enumerates routes.
- `phonet_rtnl_msg_handlers[]` binds Phonet rtnetlink opcodes to handlers with unlocked RTNL flags.

Dependencies:
- Calls directly into `pn_dev.c` address/route helpers.

Integration role:
- Userspace management surface for the Phonet address/route database.

Risks:
- Capability checks require both `CAP_NET_ADMIN` and `CAP_SYS_ADMIN`.
- Route deletion deliberately leaves RCU sync and `dev_put()` sequencing explicit.

Study notes:
- This file makes the externally managed objects in `pn_dev.c` concrete: addresses are `IFA_LOCAL`, routes are `RTA_DST` + `RTA_OIF`.

## `sources/bpf-next/net/phonet/socket.c`
Purpose: shared socket-layer machinery for Phonet protocols: release/bind/connect/accept/getname/poll/ioctl, port allocation, socket hashing, resource binding, and proc reporting.

Important symbols/configuration:
- `pnsocks` is a 16-bucket hash over local object IDs; `pn_sock_hash()` / `pn_sock_unhash()` manage membership.
- `pn_find_sock_by_sa()` and `pn_deliver_sock_broadcast()` are core receive-demux helpers.
- `pn_socket_bind()`, `pn_socket_connect()`, `pn_socket_accept()`, `pn_socket_listen()`, `pn_socket_sendmsg()` provide generic socket-family behaviors atop protocol-specific `struct proto` callbacks.
- `pn_sock_get_port()` allocates local ports within the sysctl-configured dynamic range.
- `pnres` plus `pn_sock_bind_res()` / `pn_sock_unbind_res()` implement global resource-to-socket binding for `init_net`.
- `phonet_dgram_ops` and `phonet_stream_ops` expose the user-visible socket ops tables.

Dependencies:
- Uses address helpers from `pn_dev.c`, sysctl range from `sysctl.c`, and PEP-specific fields in `struct pep_sock` for poll behavior.

Integration role:
- Common substrate used by both datagram and pipe Phonet protocols.

Risks:
- `pn_socket_autobind()` contains a deliberate comment about distinguishing “already bound” from other `-EINVAL` cases; that path is historically fragile.
- Resource binding is restricted to `init_net`, unlike object/port lookup which is per-netns.
- `pn_socket_poll()` assumes `pep_sock` layout for all stream sockets.

Study notes:
- Read this before protocol-specific files; it defines the shared object/resource addressing model.

## `sources/bpf-next/net/phonet/sysctl.c`
Purpose: exposes `/proc/sys/net/phonet/local_port_range` and stores the dynamic local port allocation range.

Important symbols/configuration:
- Default range is `0x40..0x7f`.
- `phonet_get_local_port_range()` reads the range under `seqlock`.
- `proc_local_port_range()` validates min/max ordering and uses `proc_dointvec_minmax`.
- `phonet_sysctl_init()` registers the `net/phonet` sysctl table.

Dependencies:
- Consumed by `pn_sock_get_port()` in `socket.c`.

Integration role:
- Sole visible tunable affecting automatic local port allocation.

Risks:
- Only `init_net` registration is visible here; no per-netns sysctl table handling in this file.

Study notes:
- Small but ABI-relevant because it directly changes bind/autobind behavior.

## `sources/bpf-next/net/psample/Kconfig`
Purpose: build-time toggle for the packet-sampling generic netlink channel.

Important symbols/configuration:
- `menuconfig PSAMPLE` is `tristate`, default `n`, module name `psample`.
- Help text defines it as a userspace-facing sampled-packet metadata channel.

Dependencies:
- None beyond user choice.

Integration role:
- Gates compilation of `psample.c`.

Risks:
- None; configuration-only.

Study notes:
- Confirms the feature is transport/control-plane oriented, not a packet path by itself.

## `sources/bpf-next/net/psample/Makefile`
Purpose: build recipe for the psample subsystem.

Important symbols/configuration:
- `obj-$(CONFIG_PSAMPLE) += psample.o`

Dependencies:
- Directly tied to `CONFIG_PSAMPLE`.

Integration role:
- Single-object subsystem; everything visible is in `psample.c`.

Risks:
- None.

Study notes:
- The simplicity here matches the single-file implementation.

## `sources/bpf-next/net/psample/psample.c`
Purpose: generic-netlink infrastructure for sampled packets and sample groups, including group lifetime management and packet+metadata export.

Important symbols/configuration:
- `psample_nl_family` defines the generic netlink family and two multicast groups: config and sample.
- `psample_group_get()`, `psample_group_take()`, `psample_group_put()` manage `struct psample_group` lifetime in a global list protected by `psample_groups_lock`.
- `psample_group_notify()` emits add/delete group notifications.
- `psample_sample_packet()` is the main export API: it builds a netlink message containing sample metadata, packet bytes (possibly truncated), and optional tunnel metadata.
- Under `CONFIG_INET`, tunnel info is serialized by `psample_ip_tun_to_nlattr()` and size-accounted by `psample_tunnel_meta_len()`.

Dependencies:
- Uses generic netlink, `struct psample_metadata`, `ip_tunnel_info`, and multicast listeners; exported APIs are intended for other kernel producers.

Integration role:
- Acts as a reusable userspace export bus for packet samples from elsewhere in the networking stack.

Risks:
- Message sizing is careful but fragile: metadata + packet data must stay under `PSAMPLE_MAX_PACKET_SIZE`.
- `group->seq` and `refcount` are protected only by the global spinlock; callers must respect that API.
- Uses `ktime_get_real()` timestamps, not monotonic time.

Study notes:
- Follow `psample_sample_packet()` end-to-end; it is the effective ABI definition for consumers.

## `sources/bpf-next/net/psp/Kconfig`
Purpose: build-time enablement for the PSP Security Protocol.

Important symbols/configuration:
- `config INET_PSP` is `bool`, depends on `INET`.
- Selects `SKB_DECRYPTED`, `SKB_EXTENSIONS`, and `SOCK_VALIDATE_XMIT`.
- Help text points to the external PSP architecture spec.

Dependencies:
- Requires the IPv4/IPv6 stack via `INET`.

Integration role:
- Gates all PSP support and prerequisite skb/socket facilities.

Risks:
- None in code terms; configuration is security-feature enabling.

Study notes:
- The selected symbols hint that PSP integrates with skb metadata extensions and validated transmit paths.

## `sources/bpf-next/net/psp/Makefile`
Purpose: object composition for PSP support.

Important symbols/configuration:
- `obj-$(CONFIG_INET_PSP) += psp.o`
- `psp-y := psp_main.o psp_nl.o psp_sock.o psp-nl-gen.o`

Dependencies:
- Tied to `CONFIG_INET_PSP`.

Integration role:
- Shows a split between core/device logic, netlink control, socket integration, and generated netlink boilerplate.

Risks:
- Generated `psp-nl-gen.o` is part of the ABI surface and must stay in sync with the YAML spec.

Study notes:
- Useful roadmap: `psp_main.c` for core datapath, `psp-nl-gen.*` for generic-netlink contract.

## `sources/bpf-next/net/psp/psp-nl-gen.c`
Purpose: auto-generated generic-netlink policy and op table for the PSP management API.

Important symbols/configuration:
- Defines `nla_policy` arrays for nested keys, device get/set, key rotation, RX/TX association, and stats retrieval.
- `psp_nl_ops[]` binds command IDs to pre-doit locking helpers, doit/dumpit handlers, policies, and admin-permission flags.
- `psp_nl_mcgrps[]` declares `mgmt` and `use` multicast groups.
- `psp_nl_family` registers the family as `parallel_ops = true`.

Dependencies:
- Depends on handler prototypes from `psp-nl-gen.h` and UAPI constants in `<uapi/linux/psp.h>`.

Integration role:
- Boilerplate layer between netlink messages and hand-written PSP logic elsewhere (`psp_nl_*` functions are declared, not defined here).

Risks:
- Being generated, manual edits would be overwritten.
- Policy constraints are part of the userspace ABI and must stay synchronized with the YAML source.

Study notes:
- Read this to understand exact netlink command shapes and privilege boundaries before reading handler implementations.

## `sources/bpf-next/net/psp/psp-nl-gen.h`
Purpose: generated declarations shared between PSP generic-netlink boilerplate and hand-written PSP code.

Important symbols/configuration:
- Exports `psp_keys_nl_policy`, `psp_nl_family`, multicast group enum, and prototypes for lock helpers plus command handlers.

Dependencies:
- Includes generic netlink and PSP UAPI definitions.

Integration role:
- Interface boundary between generated command table/policies and manual implementations.

Risks:
- Like the `.c` peer, it should be treated as generated ABI glue.

Study notes:
- Compact index of required handler entrypoints.

## `sources/bpf-next/net/psp/psp.h`
Purpose: internal shared declarations for the PSP subsystem.

Important symbols/configuration:
- Declares global device registry `psp_devs` and `psp_devs_lock`.
- Declares device lifecycle helpers (`psp_dev_free`, `psp_dev_check_access`, `psp_nl_notify_dev`) and association helpers.
- Inline refcount helpers `psp_dev_get/tryget/put()` centralize device lifetime handling.
- `psp_dev_is_registered()` asserts device lock ownership and checks `psd->ops`.

Dependencies:
- Depends on public `net/psp.h` types like `struct psp_dev`, `struct psp_assoc`, and parsed key structures.

Integration role:
- Internal contract across PSP core, socket, and netlink pieces.

Risks:
- Lifetime discipline is explicit and lock-order-sensitive; misuse of refcount helpers would affect unregister safety.

Study notes:
- Read alongside `psp_main.c` to understand ownership and locking assumptions.

## `sources/bpf-next/net/psp/psp_main.c`
Purpose: core PSP device registry, device lifecycle, key-size helper, and datapath header encapsulation/decapsulation helpers.

Important symbols/configuration:
- Global device registry uses `DEFINE_XARRAY_ALLOC1(psp_devs)` with `psp_devs_lock`.
- `psp_dev_create()` allocates/registers a device, validates driver ops/caps, assigns a cyclic 16-bit ID, notifies netlink, and publishes `netdev->psp_dev`.
- `psp_dev_unregister()` withdraws a device, notifies netlink, clears it from the xarray without immediate free, tears down associations, and drops the final reference.
- `psp_key_size()` maps visible PSP versions to key lengths.
- `psp_dev_encapsulate()` prepends UDP+PSP headers around a TCP packet and rewrites outer IPv4/IPv6 headers.
- `psp_dev_rcv()` validates and strips authenticated UDP+PSP encapsulation, records PSP metadata in `SKB_EXT_PSP`, rewrites outer IP headers back to the carried protocol, and optionally strips the ICV trailer.

Dependencies:
- Uses `psp_nl_family` from generated code, skb extensions, xarray/RCU/refcount infrastructure, IPv4/IPv6/UDP helpers, and PSP public header definitions.

Integration role:
- Core runtime for PSP-capable devices; drivers call into creation/unregister APIs and datapath helpers, while control plane uses the shared xarray/netlink state.

Risks:
- Encapsulation/decapsulation rewrites packet headers in place; header-length accounting must stay exact across VLAN/L2/L3 variations.
- `psp_dev_rcv()` assumes authenticated packets and does not support `CHECKSUM_COMPLETE` adjustment.
- Device unregister deliberately leaves the struct alive after xarray removal to avoid ID reuse races with outstanding refs.

Study notes:
- The locking comment near the top is important: global xarray lock first, then per-device lock.
- `psp_dev_rcv()` is the key datapath routine; trace the sequence of `pskb_may_pull`, metadata extension attach, header length calculation, and `memmove`/`skb_pull`.
