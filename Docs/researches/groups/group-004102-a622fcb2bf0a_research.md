## `sources/bpf-next/net/mptcp/subflow.c`
- Purpose: core MPTCP subflow implementation for passive/active handshakes, request-socket setup, token/HMAC validation, fallback/reset paths, receive-side DSS mapping validation, and TCP ULP/socket-op overrides.
- Important symbols: request path (`subflow_init_req`, `subflow_check_req`, `subflow_syn_recv_sock`), active connect path (`subflow_finish_connect`, `__mptcp_subflow_connect`), crypto helpers (`subflow_generate_hmac`, `subflow_thmac_valid`, `subflow_hmac_valid`), mapping pipeline (`get_mapping_status`, `validate_mapping`, `validate_data_csum`, `mptcp_subflow_data_available`), lifecycle hooks (`subflow_ulp_init/release/clone`, `mptcp_subflow_drop_ctx`, `mptcp_subflow_reset`), init (`mptcp_subflow_init`, `mptcp_subflow_v6_init`).
- Dependencies/config: heavily coupled to `protocol.h`/MPTCP core helpers, TCP request-sock ops, skb MPTCP extensions, crypto SHA/HMAC helpers, tracepoints, and conditional IPv6 paths under `CONFIG_MPTCP_IPV6`; also disables TCP MD5 coexistence and BPF sockmap protocol override when configured.
- Integration role: this is the glue between TCP sockets and the logical MPTCP connection object; it installs custom AF ops / proto ops, creates and validates JOIN/MP_CAPABLE state, hands ownership of `msk` references across request/child sockets, and converts subflow receive queues plus DSS metadata into MPTCP-level data availability.
- Risks: the file is concurrency-heavy and stateful; subtle bugs are likely around request ownership, `sock_put` balancing, syncookie JOIN reconstruction, fallback-vs-reset decisions, mapping/csum state carried across multiple skbs, and lock ordering between listener/subflow/msk cleanup paths.
- Study notes: track three main state machines separately: handshake establishment, fallback/reset/error handling, and DSS mapping consumption; the repeated pattern is “parse option -> validate policy/token/HMAC -> attach or fallback -> propagate parent state”.

## `sources/bpf-next/net/mptcp/syncookies.c`
- Purpose: best-effort auxiliary state store for MP_JOIN when TCP syncookies are in use, because cookie ACKs do not carry enough MPTCP state to reconstruct JOIN directly.
- Important symbols: `join_entry` table, `COOKIE_JOIN_SLOTS`, `mptcp_join_entry_hash`, writer `subflow_init_req_cookie_join_save`, reader `mptcp_token_join_cookie_init_state`, init `mptcp_join_cookie_init`.
- Dependencies/config: depends on `protocol.h`, `mptcp_token_get_sock`, request-sock layout (`subflow_req->sk.req.ireq_net`), skb sequence metadata, per-slot spinlocks, and `net_hash_mix`.
- Integration role: called from `subflow.c` during syncookie MP_JOIN SYN/SYNACK handling to stash and later restore token/nonces/IDs plus acquire the owning `mptcp_sock`.
- Risks: fixed-size hash table with overwrite-on-collision behavior, no timeout/aging, and only “best effort” validation; correctness depends on hash matching between SYN and ACK and on prompt consumption before another JOIN reuses the slot.
- Study notes: this is intentionally narrow in scope; it does not verify HMAC itself, only reconstructs enough state so later JOIN ACK validation in `subflow.c` can proceed.

## `sources/bpf-next/net/mptcp/token.c`
- Purpose: token allocation, lookup, promotion, iteration, and teardown for MPTCP connections and pending request sockets.
- Important symbols: `token_bucket`, `TOKEN_MAX_CHAIN_LEN`, bucket helpers (`token_bucket`, `__token_lookup_req`, `__token_lookup_msk`, `__token_bucket_busy`), creators (`mptcp_token_new_request`, `mptcp_token_new_connect`), transition (`mptcp_token_accept`), lookups (`mptcp_token_exists`, `mptcp_token_get_sock`, `mptcp_token_iter_next`), destroyers (`mptcp_token_destroy_request`, `mptcp_token_destroy`), init (`mptcp_token_init`).
- Dependencies/config: uses large system hash allocation, RCU/nulls hlist patterns, refcount-safe socket acquisition, MPTCP crypto key hashing, and socket protocol accounting via `sock_prot_inuse_add`.
- Integration role: provides the rendezvous key for MP_JOIN; request sockets temporarily own tokens until accepted, then the accepted `mptcp_sock` replaces the request entry in the same bucket.
- Risks: bucket chain length is capped at 4, so heavy collision domains can return `-EBUSY`; lookup correctness relies on RCU retry patterns and revalidation after ref acquisition; destroy paths must match insertion state exactly or leave stale tokens.
- Study notes: the file’s core invariant is “a token is either on a req chain or an msk chain, never both for steady state”; follow how `mptcp_token_accept` migrates between them without decrementing `chain_len`.

## `sources/bpf-next/net/mptcp/token_test.c`
- Purpose: KUnit coverage for basic token lifecycle behavior on request sockets and established `mptcp_sock` instances.
- Important symbols: test builders (`build_req_sock`, `build_icsk`, `build_ctx`, `build_msk`), cases (`mptcp_token_test_req_basic`, `mptcp_token_test_msk_basic`, `mptcp_token_test_accept`, `mptcp_token_test_destroyed`), suite `mptcp_token_suite`.
- Dependencies/config: depends on KUnit, `protocol.h`, `init_net`, `tcp_prot`, and exported token helpers; also assumes enough fake object setup for token code to dereference `sk_prot`, `sk_refcnt`, and ULP context.
- Integration role: unit-tests the standalone token container logic rather than full handshake/subflow behavior.
- Risks: coverage is narrow; it does not exercise hash collisions, namespace filtering beyond `init_net`, iteration, or concurrent lookup/removal behavior. `build_icsk()` plus passing `(struct sock *)icsk` relies on structure layout assumptions visible in test intent but not validated here.
- Study notes: good reference for minimum fields token helpers need initialized on fake sockets and request socks.

## `sources/bpf-next/net/ncsi/Kconfig`
- Purpose: build-time configuration for NCSI support and two optional OEM command features.
- Important symbols/configuration: `NET_NCSI` base bool depending on `INET`; optional `NCSI_OEM_CMD_GET_MAC`; optional `NCSI_OEM_CMD_KEEP_PHY`.
- Dependencies/config: both optional knobs depend on `NET_NCSI`; no tristate here, so the subsystem is built in/out as a boolean.
- Integration role: gates whether the `net/ncsi` objects are built and whether OEM MAC retrieval / Intel keep-PHY flows are compiled into management logic.
- Risks: feature behavior in `ncsi-manage.c` is compile-time conditional via `IS_ENABLED(...)`; turning these on changes probing/config state-machine paths.
- Study notes: read this together with `ncsi-manage.c` state transitions for probe/config flows guarded by these options.

## `sources/bpf-next/net/ncsi/Makefile`
- Purpose: object list for the NCSI subsystem.
- Important symbols/configuration: `obj-$(CONFIG_NET_NCSI) += ncsi-cmd.o ncsi-rsp.o ncsi-aen.o ncsi-manage.o ncsi-netlink.o`.
- Dependencies/config: entire directory is built only under `CONFIG_NET_NCSI`.
- Integration role: shows the subsystem split: command transmitter, response parser, async event handler, device/channel manager, and generic netlink interface.
- Risks: no explicit ordering issues are visible here, but the absence of separate packet/header sources means ABI structs live in headers and are shared broadly.
- Study notes: useful as a map of the NCSI implementation surface before reading individual files.

## `sources/bpf-next/net/ncsi/internal.h`
- Purpose: private NCSI subsystem contract: enums, protocol/vendor constants, in-memory state structs, list macros, and internal function declarations.
- Important symbols: capability/mode enums; OEM IDs and payload offsets/lengths; state structs (`ncsi_channel`, `ncsi_package`, `ncsi_request`, `ncsi_dev_priv`); state-machine enums (`ncsi_dev_state_*`); iteration macros (`NCSI_FOR_EACH_*`); public-private helper prototypes.
- Dependencies/config: ties together Linux timers, workqueues, netlink (`nlmsghdr`, `genl_info`), list/RCU usage, and NCSI public `struct ncsi_dev`.
- Integration role: central shared schema for all `net/ncsi/*.c` files; most cross-file communication happens through these structs and enums.
- Risks: several structs contain lock-protected mutable arrays, raw bitmaps, and pointer-owned dynamic allocations (`addrs`, `vids`, skbs); correct lifetime and lock discipline are critical but not enforced here.
- Study notes: treat `ncsi_dev_priv` plus `ncsi_channel.state` as the key control-plane model; many functions mutate these fields indirectly through work/timer/response callbacks.

## `sources/bpf-next/net/ncsi/ncsi-aen.c`
- Purpose: parse and handle NCSI asynchronous event notifications (AEN), especially link-state changes and reconfiguration requests.
- Important symbols: validator `ncsi_validate_aen_pkt`; handlers `ncsi_aen_handler_lsc`, `ncsi_aen_handler_cr`, `ncsi_aen_handler_hncdsc`; dispatch table `ncsi_aen_handlers`; entrypoint `ncsi_aen_handler`.
- Dependencies/config: depends on packet structs from `ncsi-pkt.h`, device/channel lookup and reconfiguration helpers from `internal.h`, and netdev logging.
- Integration role: async side channel into the management state machine; AENs can reshuffle active channels, move channels back onto the config queue, or update cached link/HNC-driver status without waiting for polled commands.
- Risks: handler decisions depend on current channel/package multi-channel policy and list membership (`link` queue); races with monitor/config paths are possible if state transitions are not consistently locked.
- Study notes: `LSC` is the most behaviorally important path; it decides whether to fail over Tx, reset the device, or leave channels active purely for future AEN reception.

## `sources/bpf-next/net/ncsi/ncsi-cmd.c`
- Purpose: construct and transmit NCSI command packets, including standard commands and OEM/netlink-driven payloads.
- Important symbols: checksum/header builders (`ncsi_calculate_checksum`, `ncsi_cmd_build_header`), per-command emitters (`ncsi_cmd_handler_*`), dispatch table `ncsi_cmd_handlers`, request allocator `ncsi_alloc_command`, top-level sender `ncsi_xmit_cmd`.
- Dependencies/config: uses packet layouts in `ncsi-pkt.h`, request allocation/free in `ncsi-manage.c`, Ethernet framing helpers, `dev_queue_xmit`, and optional netlink metadata tracking.
- Integration role: common transmit path for probe/config/suspend workqueue logic, timer-driven monitor polls, OEM commands, and user-triggered netlink send-command requests.
- Risks: command correctness depends on exact payload sizing/alignment and checksum placement; OEM handling is especially sensitive because `nca->payload` may be caller-specified and copied via `unsafe_memcpy` under the assumption that skb sizing was already correct.
- Study notes: the handler table doubles as the protocol “ABI map” for fixed payload sizes; negative payload entries mean caller-managed variable-length commands.

## `sources/bpf-next/net/ncsi/ncsi-manage.c`
- Purpose: main NCSI control-plane manager implementing device registration, package/channel discovery, configuration, suspend/reset flows, monitor timers, VLAN-triggered reconfiguration, and active-channel selection.
- Important symbols: global registry (`ncsi_dev_list`, `ncsi_dev_lock`), channel/package CRUD (`ncsi_add/find/remove_*`), request lifecycle (`ncsi_alloc_request`, `ncsi_free_request`, timeout handler), work/state machines (`ncsi_probe_channel`, `ncsi_configure_channel`, `ncsi_suspend_channel`, `ncsi_dev_work`, `ncsi_process_next_channel`, `ncsi_reset_dev`), monitor (`ncsi_channel_monitor`, start/stop helpers), registration API (`ncsi_register_dev`, `ncsi_start_dev`, `ncsi_stop_dev`, `ncsi_unregister_dev`).
- Dependencies/config: broadest subsystem dependency surface; uses all NCSI packet send helpers, netdevice/VLAN APIs, workqueues, timers, OF properties for Mellanox multi-host, and `IS_ENABLED(CONFIG_NCSI_OEM_CMD_*)` branches.
- Integration role: orchestration hub for the entire NCSI subsystem; command senders and response handlers mostly mutate state so this file can drive the next transition.
- Risks: large explicit state machine with many fallthroughs and rescheduling points; failures can leave channels queued, marked dirty, invisible, or pending reset. There are also ownership/concurrency edges around request timers, monitor timers, queue/list manipulation, and RCU iteration mixed with direct frees.
- Study notes: read by state family: probe (`0x02xx`), config (`0x03xx`), suspend (`0x04xx`). The `channel_queue` is the worklist connecting discovery/policy decisions to concrete configuration or suspension actions.

## `sources/bpf-next/net/ncsi/ncsi-netlink.c`
- Purpose: generic netlink API for querying NCSI topology/state, forcing package/channel policy, and sending raw commands to the device.
- Important symbols: policy `ncsi_genl_policy`; device lookup `ndp_from_ifindex`; serializers `ncsi_write_channel_info`, `ncsi_write_package_info`; commands `ncsi_pkg_info_nl`, `ncsi_pkg_info_all_nl`, `ncsi_set_interface_nl`, `ncsi_clear_interface_nl`, `ncsi_send_cmd_nl`, `ncsi_set_package_mask_nl`, `ncsi_set_channel_mask_nl`; response/error emitters `ncsi_send_netlink_rsp/timeout/err`; family `ncsi_genl_family`.
- Dependencies/config: relies on `uapi/linux/ncsi.h`, generic netlink APIs, internal package/channel models, and response/request objects from the core NCSI subsystem.
- Integration role: user-space control/inspection plane layered on top of the same management state used internally; policy changes typically trigger `ncsi_reset_dev()` to reconfigure hardware.
- Risks: several `nla_put*` calls ignore return values in serializers, so buffer exhaustion would surface late; raw command send path trusts user-provided binary payload format after only basic length/range checks.
- Study notes: there is a small typo/oddity in `ndp_from_ifindex()` with `struct ncsi_dev;` as a standalone declaration; functionally the file centers on translating between nested netlink attributes and internal package/channel structures.

## `sources/bpf-next/net/ncsi/ncsi-netlink.h`
- Purpose: private declarations for netlink response/timeout/error helpers used by other NCSI source files.
- Important symbols: `ncsi_send_netlink_rsp`, `ncsi_send_netlink_timeout`, `ncsi_send_netlink_err`.
- Dependencies/config: includes `internal.h` to share request/package/channel types and `linux/netdevice.h` for device references.
- Integration role: narrow interface from response/timeout paths back into the generic netlink transport layer.
- Risks: thin header only; correctness issues live in implementation, but this file makes cross-module coupling explicit.
- Study notes: read alongside `ncsi-rsp.c` and `ncsi-manage.c` timeout handling to understand when each notification is emitted.

## `sources/bpf-next/net/ncsi/ncsi-pkt.h`
- Purpose: on-wire NCSI packet layout definitions and protocol constants for commands, responses, AENs, response codes, and OEM payload framing.
- Important symbols: common headers (`ncsi_pkt_hdr`, `ncsi_cmd_pkt_hdr`, `ncsi_rsp_pkt_hdr`, `ncsi_aen_pkt_hdr`), concrete command/response structs, OEM response wrappers, statistic payload structs, and the `NCSI_PKT_CMD_*` / `NCSI_PKT_RSP_*` / `NCSI_PKT_AEN_*` constant sets.
- Dependencies/config: shared by all command, response, and AEN code; includes ABI-relevant struct layout details like `__packed __aligned(4)` on `ncsi_rsp_gcps_pkt`.
- Integration role: de facto protocol ABI definition for this subsystem; command builders and response validators depend on exact lengths and field placement here.
- Risks: any layout mismatch or incorrect payload constant would break interoperability; variable-length payload structs (`data[]`, `addresses[][ETH_ALEN]`) require extra care from callers when sizing and validating skbs.
- Study notes: this is the best anchor for understanding magic payload sizes used in `ncsi-cmd.c` and `ncsi-rsp.c`.

## `sources/bpf-next/net/ncsi/ncsi-rsp.c`
- Purpose: validate received NCSI responses, dispatch them by packet type, update cached device/package/channel state, and bridge netlink-originated requests back to userspace.
- Important symbols: validator `ncsi_validate_rsp_pkt`; BCD helper `decode_bcd_u8`; many per-response handlers (`ncsi_rsp_handler_*`), especially capability/version/state/statistics/OEM/GMCMA handlers; dispatch table `ncsi_rsp_handlers`; receive entrypoint `ncsi_rcv_rsp`.
- Dependencies/config: depends on `ncsi-pkt.h`, command/request state from `internal.h`, netlink helper hooks, and AEN delegation for `NCSI_PKT_AEN`.
- Integration role: this is the receive-side counterpart to `ncsi-cmd.c`; it completes request lifecycles, feeds data back into the management state machine, and triggers netlink replies for user-driven commands.
- Risks: variable-length handlers (`GP`, `OEM`, `PLDM`, `GMCMA`) rely on payload lengths validated elsewhere; several handlers allocate/replace filter tables without visible cleanup of previously allocated buffers in the same path, so repeated probing/reset patterns deserve scrutiny. Dispatch also assumes request ID uniqueness until timeout/free.
- Study notes: the file’s logic splits cleanly into “validate common framing”, “update internal caches/modes/stats”, and “free request / notify netlink”; response handlers are mostly state mutation with minimal control flow.
