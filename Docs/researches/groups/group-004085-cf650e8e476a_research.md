## `sources/bpf-next/net/key/af_key.c`
- Purpose: kernel PF_KEYv2 socket implementation that bridges userland key managers to the XFRM/IPsec subsystem. It parses SADB messages, maps them to `xfrm_state`/`xfrm_policy`, emits async notifications, and supports dumps, flushes, migration, and NAT-T metadata.
- Important symbols: `struct pfkey_sock` holds per-socket dump state and registration flags; `pfkey_funcs[]` dispatches SADB message types; `pfkeyv2_mgr` registers PF_KEY as an `xfrm_mgr`; `pfkey_process()` is the main request path after `pfkey_sendmsg()` validation; `__pfkey_xfrm_state2msg()` and `pfkey_msg2xfrm_state()` are the core ABI translators.
- Configuration/dependencies: depends heavily on `net/xfrm.h`, PF_KEY/SADB ABI structs from `linux/pfkeyv2.h`, network namespaces via `pfkey_net_id`, and optionally `CONFIG_PROC_FS` and `CONFIG_NET_KEY_MIGRATE`.
- Integration role: this file is effectively the PF_KEY compatibility/control plane for XFRM. It registers the `PF_KEY` socket family, per-net socket tracking, `/proc/net/pfkey`, and XFRM callbacks for SA/policy events, acquire, compile-policy, NAT mapping, and migration.
- Risks: parser correctness is critical because `parse_exthdrs()` and the many `verify_*` helpers gate kernel state creation from raw socket input; dump lifecycle is stateful and lock-sensitive (`dump_lock`, RCU, receive-buffer backpressure); multiple paths mix per-net locking, socket lifetime, and async notification; PF_KEY is explicitly deprecated here and scheduled for removal in 2027.
- Study notes: trace request flow as `pfkey_sendmsg()` -> `pfkey_get_base_msg()` -> `pfkey_process()` -> handler in `pfkey_funcs[]`. For SA/policy encoding, compare `pfkey_xfrm_state2msg()` with `pfkey_msg2xfrm_state()` and `pfkey_xfrm_policy2msg()` with `pfkey_spdadd()`.

## `sources/bpf-next/net/l2tp/Kconfig`
- Purpose: build-time feature matrix for the L2TP subsystem and its optional components.
- Important configuration: `L2TP` is the root tristate and selects `NET_UDP_TUNNEL`; `L2TP_V3` enables v3-only features; `L2TP_IP` adds plain-IP encapsulation sockets; `L2TP_ETH` adds Ethernet pseudowires; `L2TP_DEBUGFS` adds runtime debug visibility gated by `DEBUG_FS`.
- Dependencies: `L2TP` depends on `INET`; `L2TP_IP` and `L2TP_ETH` both depend on `L2TP_V3`; `L2TP_DEBUGFS` depends on both `L2TP` and `DEBUG_FS`.
- Integration role: these symbols drive which objects in `net/l2tp/Makefile` are built and therefore which transport/pseudowire management surfaces exist in the kernel image.
- Risks: several features are modular and optional, so runtime behavior depends on module availability; v3-only options are easy to misread if studying only the dataplane code.
- Study notes: use this file first to bound which codepaths matter for a given kernel config, especially `L2TP_IP`, `L2TP_ETH`, and `L2TP_DEBUGFS`.

## `sources/bpf-next/net/l2tp/Makefile`
- Purpose: Kbuild wiring for L2TP objects and their module/built-in behavior.
- Important configuration logic: `obj-$(CONFIG_L2TP) += l2tp_core.o`; `CFLAGS_l2tp_core.o += -I$(src)` exposes local headers; the `$(subst y,$(CONFIG_L2TP),...)` pattern forces satellites like `l2tp_ppp.o`, `l2tp_ip.o`, `l2tp_netlink.o`, `l2tp_eth.o`, and `l2tp_debugfs.o` to follow `L2TP`’s built-in/module mode.
- Dependencies: `l2tp_ip6.o` is built only when both `CONFIG_IPV6` is non-empty and `CONFIG_L2TP_IP` follows `CONFIG_L2TP`.
- Integration role: this file explains why `l2tp_netlink.o` is tied to `CONFIG_L2TP_V3`, and why transport/pseudowire modules load beside `l2tp_core`.
- Risks: the `subst` trick is easy to miss; it changes module linkage semantics and matters for symbol availability and init ordering.
- Study notes: when mapping config to binaries, read this alongside `Kconfig`, not in isolation.

## `sources/bpf-next/net/l2tp/l2tp_core.c`
- Purpose: common L2TP dataplane/runtime core for tunnel/session lifetime, lookup tables, receive sequencing/reordering, transmit encapsulation, and per-net cleanup.
- Important symbols: `struct l2tp_net` owns per-net tunnel/session IDRs and v3 collision hash; `l2tp_tunnel_register()` and `l2tp_session_register()` publish objects; `l2tp_recv_common()` handles cookie checks, sequence parsing, reorder queueing, and handoff; `l2tp_xmit_skb()` and `l2tp_xmit_core()` build L2TP/UDP/IP headers and queue packets; `l2tp_wq` serializes async delete work.
- Dependencies: relies on `l2tp_core.h`, socket APIs, UDP tunnel helpers, IPv4/IPv6 routing and checksum helpers, XFRM-related helpers, tracepoints via `trace.h`, per-net registration, IDR/RCU/list primitives.
- Integration role: all higher-level modules (`l2tp_eth`, `l2tp_ip`, `l2tp_ip6`, netlink-driven pseudowires) depend on this file’s exported tunnel/session APIs and shared packet-processing helpers.
- Risks: v3 session-ID collision handling is subtle (`l2tp_session_collision_add/del`, `hlist`, `coll_list` refcounts); async delete uses workqueues plus reference counting and can race with namespace exit; receive reordering has several recovery heuristics (`reorder_skip`, `nr_oos_count`) that affect correctness under loss/reordering.
- Study notes: follow lifecycle in order: `l2tp_tunnel_create()` -> `l2tp_tunnel_register()` -> `l2tp_session_create()` -> `l2tp_session_register()`. For dataplane, compare `l2tp_udp_encap_recv()`/`l2tp_recv_common()` with `l2tp_xmit_core()`.

## `sources/bpf-next/net/l2tp/l2tp_core.h`
- Purpose: shared internal ABI for L2TP core and companion modules.
- Important symbols: `struct l2tp_session` and `struct l2tp_tunnel` define runtime state, refs, stats, callbacks, reorder queues, cookies, and socket association; `struct l2tp_session_cfg` and `struct l2tp_tunnel_cfg` are creation-time config carriers; `struct l2tp_nl_cmd_ops` is the pseudowire plug-in interface used by netlink management.
- Dependencies: includes socket/dst headers and optionally XFRM; exposes helpers used across `l2tp_core.c`, `l2tp_eth.c`, `l2tp_ip.c`, `l2tp_ip6.c`, and `l2tp_netlink.c`.
- Integration role: this header is the contract for pseudowire modules and transport modules, including exported create/register/delete/lookups and small inline helpers like `l2tp_get_l2specific_len()` and `l2tp_v3_ensure_opt_in_linear()`.
- Risks: object lifetimes depend on callers respecting refcount semantics documented here; many fields are callback-driven and not internally guarded beyond the stated locking/RCU conventions.
- Study notes: read the comments on `recv_skb`, `session_close`, and the two-step create/register model; they explain most cross-file interactions.

## `sources/bpf-next/net/l2tp/l2tp_debugfs.c`
- Purpose: debugfs renderer for inspecting L2TP tunnels and sessions.
- Important symbols: `rootdir`, `struct l2tp_dfs_seq_data`, and the `seq_operations` implement `/sys/kernel/debug/l2tp/tunnels`; `l2tp_dfs_next_tunnel()` and `l2tp_dfs_next_session()` advance with held refs; `l2tp_dfs_seq_tunnel_show()` and `l2tp_dfs_seq_session_show()` print core state and delegate to per-session `show()`.
- Dependencies: gated by `CONFIG_L2TP_DEBUGFS`; depends on `l2tp_core.h`, seq_file, debugfs, net namespaces, and socket/address helpers.
- Integration role: operational observability layer for the L2TP subsystem. It traverses exported core lookup APIs rather than touching private IDRs directly.
- Risks: namespace selection is based on the opener PID via `get_net_ns_by_pid(current->pid)`, so visibility is namespace-relative; ref handling across seq iteration is careful and easy to break if extended.
- Study notes: output format mirrors core/session stats and optional pseudowire-specific details. Session `show()` hooks are the extension point.

## `sources/bpf-next/net/l2tp/l2tp_eth.c`
- Purpose: L2TPv3 Ethernet pseudowire implementation that exposes a `net_device` per session.
- Important symbols: `struct l2tp_eth` ties `netdev_priv()` to the session; `struct l2tp_eth_sess` stores the RCU-protected device pointer in session private data; `l2tp_eth_create()` creates both session and netdevice; `l2tp_eth_dev_recv()` injects decapsulated Ethernet frames into the stack; `l2tp_eth_delete()` unregisters the device when the session closes.
- Dependencies: depends on `l2tp_core.h`, netdevice APIs, RTNL/RCU, Ethernet helpers, and the netlink pseudowire registration API.
- Integration role: registers itself through `l2tp_nl_register_ops(L2TP_PWTYPE_ETH, ...)`, so session creation is driven by `l2tp_netlink.c` but dataplane TX/RX is handled here with core helpers.
- Risks: lifetime coupling between session and netdevice is delicate; the code intentionally registers the session before publishing `spriv->dev` under RTNL to avoid delete races; MTU/headroom calculation depends on underlay socket/IP overhead and can fall back conservatively.
- Study notes: key flow is `l2tp_eth_create()` -> `l2tp_session_register()` -> `register_netdevice()`. RX path uses `dev_forward_skb()`, TX path uses `l2tp_xmit_skb()`.

## `sources/bpf-next/net/l2tp/l2tp_ip.c`
- Purpose: IPv4 L2TPv3 plain-IP encapsulation transport and control socket family.
- Important symbols: `struct l2tp_ip_net` maintains per-net socket hash/bind tables; `struct l2tp_ip_sock` adds `conn_id` and `peer_conn_id`; `l2tp_ip_recv()` demuxes data vs control by the first 32-bit session ID; `l2tp_ip_bind()`/`connect()` bind sockets to tunnel IDs and addresses; `l2tp_ip_sendmsg()` prepends zero session ID for control traffic.
- Dependencies: depends on `l2tp_core.h`, `IPPROTO_L2TP` protocol registration, IPv4 routing, XFRM policy checks, and inet proto/protosw registration.
- Integration role: provides the `L2TPIP` userspace socket endpoint used by kernel-created IP-encap tunnels and by user daemons sending control frames, while delegating data packets into `l2tp_recv_common()`.
- Risks: bind uniqueness is enforced on `(local, remote, ifindex, conn_id)` and is custom to this module; receive path must distinguish session traffic from control traffic purely by on-wire layout; tunnel teardown is coupled to socket destroy via `l2tp_ip_destroy_sock()`.
- Study notes: data path is `l2tp_ip_recv()` -> `l2tp_v3_session_get()` -> `l2tp_recv_common()`. Control path is `l2tp_ip_recv()` with `session_id == 0`, then bind-table lookup and `sk_receive_skb()`.

## `sources/bpf-next/net/l2tp/l2tp_ip6.c`
- Purpose: IPv6 counterpart to `l2tp_ip.c` for L2TPv3 plain-IP encapsulation.
- Important symbols: `struct l2tp_ip6_net`, `struct l2tp_ip6_sock`, `l2tp_ip6_recv()`, `l2tp_ip6_bind()`/`connect()`, `l2tp_ip6_sendmsg()`, and `l2tp_ip6_push_pending_frames()`.
- Dependencies: IPv6-specific routing, flowlabel/options handling, protocol registration via `inet6_add_protocol()`/`inet6_register_protosw()`, and the same core L2TP helpers as IPv4.
- Integration role: same transport/control role as the IPv4 file, but with IPv6 address validation, scope handling, extension-header send control, and IPv6 error/reporting paths.
- Risks: IPv6 send path is substantially more complex than IPv4 because it handles ancillary data, flow labels, and pending-frame assembly; bind rules around link-local addresses and scope IDs are easy to get wrong; destroy path must flush pending frames before tunnel delete.
- Study notes: compare this file directly with `l2tp_ip.c`; most logic is parallel, but `sendmsg`/bind semantics differ much more than the receive side.

## `sources/bpf-next/net/l2tp/l2tp_netlink.c`
- Purpose: generic-netlink management plane for creating, deleting, modifying, querying, and dumping L2TP tunnels and sessions.
- Important symbols: `l2tp_nl_family`, `l2tp_nl_ops[]`, `l2tp_nl_policy[]`, and `l2tp_nl_cmd_ops[]`; `l2tp_nl_cmd_tunnel_create()` and `l2tp_nl_cmd_session_create()` are the key provisioning entry points; `l2tp_nl_tunnel_send()` and `l2tp_nl_session_send()` encode state/stats to netlink replies and multicast notifications.
- Dependencies: depends on generic netlink, `linux/l2tp.h` attributes/commands, and the core tunnel/session APIs plus pseudowire plug-in ops from `l2tp_core.h`.
- Integration role: central control interface for L2TPv3 management. It provisions core tunnels, dispatches session creation to pseudowire modules such as `l2tp_eth`, and exposes dump/get APIs for operational tooling.
- Risks: most ops use `GENL_DONT_VALIDATE_STRICT`, so semantic validation is largely manual in command handlers; session creation can trigger module autoload based on pseudowire type; stats and address encoding vary by encapsulation and AF, so user/kernel ABI coupling is tight.
- Study notes: read create flows in tandem with core registration functions. The netlink layer does not implement pseudowires itself; it selects a registered `l2tp_nl_cmd_ops[pw_type]` backend.
