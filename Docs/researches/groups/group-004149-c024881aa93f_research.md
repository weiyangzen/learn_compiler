## `sources/bpf-next/net/tipc/crypto.c`
- Purpose: full TIPC crypto engine for key validation/generation, AEAD setup, encrypt/decrypt, encrypted header handling, key distribution, rekey scheduling, and TX/RX key state transitions.
- Important symbols/config: `sysctl_tipc_max_tfms`, `sysctl_tipc_key_exchange_enabled`; key slots `KEY_MASTER/KEY_1..KEY_3`; timers `TIPC_TX_*` and `TIPC_RX_*`; core structs `tipc_key`, `tipc_tfm`, `tipc_aead`, `tipc_crypto`; only `"gcm(aes)"` is accepted in `tipc_aead_key_validate()`.
- Dependencies/integration: Linux crypto AEAD API, RNG, RCU/refcount/per-cpu state, `sk_buff` SG mapping, bearer send path, node lookup, TIPC workqueues, and `tipc_rcv()`/`tipc_crypto_msg_rcv()`; `tipc_crypto_xmit()` and `tipc_crypto_rcv()` are the main integration points for packet path code.
- Risks: concurrency is intricate across RCU, spinlocks, atomics, async crypto callbacks, and delayed work; sequence-number wrap triggers key revocation; negative/zero `users` counts are overloaded as lifecycle signals; TX can decrypt via cloned cluster keys, so ownership/refcount mistakes here would be severe.
- Study notes: `tipc_ehdr_build()` chooses cluster-wide vs per-peer sequence space; RX can realign unknown key slots with `tipc_crypto_key_try_align()`; key exchange is carried in `MSG_CRYPTO/KEY_DISTR_MSG`; TX rekeying clones current key material, regenerates bytes, attaches as pending, then distributes.

## `sources/bpf-next/net/tipc/crypto.h`
- Purpose: public crypto interface and on-wire encrypted-header definition for TIPC.
- Important symbols/config: `TIPC_EVERSION`, AES-GCM constants, crypto modes `CLUSTER_KEY` and `PER_NODE_KEY`, `struct tipc_ehdr`, `EHDR_SIZE/EHDR_CFG_SIZE/EMSG_OVERHEAD`, and inline helpers for `msg_key_gen` and `msg_key_mode`.
- Dependencies/integration: gated by `CONFIG_TIPC_CRYPTO`; included by link/path code so payload sizing and protocol parsing can account for crypto overhead and `MSG_CRYPTO` control messages.
- Risks: `struct tipc_ehdr` is bitfield/endian sensitive and part of the wire ABI; any layout drift breaks interoperability.
- Study notes: header word 0 multiplexes sender/receiver key state, keepalive, master-key, and “no RX key” hints; LINK_CONFIG uses node ID instead of address in the trailing union.

## `sources/bpf-next/net/tipc/diag.c`
- Purpose: registers TIPC with `SOCK_DIAG` so userspace can dump AF_TIPC socket state.
- Important symbols/config: `tipc_sock_diag_handler`, `tipc_diag_dump()`, `tipc_sock_diag_handler_dump()`, and cookie helper `__tipc_diag_gen_cookie()`.
- Dependencies/integration: uses generic netlink/sock_diag plumbing plus TIPC helpers `tipc_nl_sk_walk()`, `tipc_sk_fill_sock_diag()`, `tipc_dump_start()`, and `tipc_dump_done()`.
- Risks: only dump mode is supported; malformed request length returns `-EINVAL`, everything else falls back to `-EOPNOTSUPP`.
- Study notes: this file is small but important for observability; module init/exit only registers/unregisters the handler.

## `sources/bpf-next/net/tipc/discover.c`
- Purpose: bearer-level discovery and address-trial logic for establishing links to peers.
- Important symbols/config: `struct tipc_discoverer`; timer intervals `TIPC_DISC_INIT/FAST/SLOW`; message builders `tipc_disc_init_msg()` and `tipc_disc_msg_xmit()`; receive path `tipc_disc_rcv()`; lifecycle APIs `tipc_disc_create/reset/delete()`.
- Dependencies/integration: depends on bearer media address conversion, node address trial/selection, node duplicate detection, bearer transmit, and namespace state such as `trial_addr`, `addr_trial_end`, and network ID.
- Risks: timer-driven resend logic and address-trial transitions are stateful; discovery messages are only sanity-checked structurally here, not authenticated; duplicate-address handling is advisory (`disc_dupl_alert()`), not recovery.
- Study notes: trial mode uses `DSC_TRIAL_MSG`/`DSC_TRIAL_FAIL_MSG` before a node commits to an address; resend interval doubles up to fast/slow caps depending on whether links exist.

## `sources/bpf-next/net/tipc/discover.h`
- Purpose: exports the discovery subsystem API.
- Important symbols/config: opaque `struct tipc_discoverer`; creation/reset/deletion APIs and notification hooks `tipc_disc_add_dest()` / `tipc_disc_remove_dest()`.
- Dependencies/integration: used by bearer/link setup code to manage periodic discovery and to feed incoming discovery frames into `tipc_disc_rcv()`.
- Risks: interface is intentionally thin; correctness depends on callers pairing create/delete and keeping bearer ownership consistent.
- Study notes: no wire-format details here; those live entirely in `discover.c`.

## `sources/bpf-next/net/tipc/eth_media.c`
- Purpose: Ethernet media adapter for TIPC bearer operations.
- Important symbols/config: conversion helpers `tipc_eth_addr2str()`, `tipc_eth_addr2msg()`, `tipc_eth_raw2addr()`, `tipc_eth_msg2addr()`, and exported `eth_media_info`.
- Dependencies/integration: plugs into generic bearer/media code via function pointers like `tipc_l2_send_msg`, `tipc_enable_l2_media`, and `tipc_disable_l2_media`.
- Risks: assumes fixed `ETH_ALEN` layout and TIPC media-info offsets; any mismatch in discovery-message encoding would break peer addressing.
- Study notes: minimal logic; mostly a format shim plus default link priority/tolerance/window registration.

## `sources/bpf-next/net/tipc/group.c`
- Purpose: implements TIPC group messaging membership, per-member flow control, broadcast ordering, and group protocol control messages.
- Important symbols/config: member FSM `enum mbr_state`; `struct tipc_member` and `struct tipc_group`; flow-control constants `ADV_UNIT/ADV_IDLE/ADV_ACTIVE`; protocol helpers `tipc_group_proto_xmit()/tipc_group_proto_rcv()`; receive filtering in `tipc_group_filter_msg()`.
- Dependencies/integration: ties together name subscriptions (`tipc_topsrv_kern_subscr`), node distribution transmit, socket wakeups via `open`, multicast/broadcast sequencing, and diag export via `tipc_group_fill_sock_diag()`.
- Risks: member state transitions are subtle, especially reclaim/remit paths and broadcast ack tracking; ordering uses deferred queues keyed by group broadcast sequence, so off-by-one errors would misdeliver or stall messages; receive window accounting is in blocks, not bytes.
- Study notes: members live in an RB-tree keyed by `(node,port)` plus auxiliary lists for `active`, `pending`, and `small_win`; the code distinguishes “receiver” vs “sender” eligibility by member state, not by separate role objects.

## `sources/bpf-next/net/tipc/group.h`
- Purpose: public API for TIPC group messaging and membership/flow-control helpers.
- Important symbols/config: creation/deletion, destination enumeration, self-description, congestion predicates, protocol/event receive handlers, and sock-diag export.
- Dependencies/integration: consumed by socket and message-path code that needs to manage group membership and route multicast/group control traffic.
- Risks: API exposes many mutating helpers; callers must preserve ordering between protocol receive, member events, and window updates.
- Study notes: header reflects that group support is tightly coupled to socket receive buffers and xmit queues.

## `sources/bpf-next/net/tipc/ib_media.c`
- Purpose: InfiniBand media adapter equivalent to the Ethernet adapter.
- Important symbols/config: `TIPC_MAX_IB_LINK_WIN`, address conversion helpers, and exported `ib_media_info`.
- Dependencies/integration: uses `INFINIBAND_ALEN`, shared bearer send/enable/disable callbacks, and bearer broadcast address for broadcast detection.
- Risks: message encoding here copies raw IB address bytes directly, unlike Ethernet’s explicit type/offset header, so interoperability depends on matching decode expectations.
- Study notes: `tipc_ib_addr2str()` prints the full hardware address, and max link window is capped lower than generic max (`500`).

## `sources/bpf-next/net/tipc/link.c`
- Purpose: central TIPC link-layer implementation: FSM, sequencing, retransmission, congestion windowing, fragmentation/bundling, broadcast support, failover/synchronization tunneling, protocol messaging, and netlink stats export.
- Important symbols/config: `struct tipc_link`, `struct tipc_stats`, FSM state constants (`LINK_*`), `tipc_link_xmit()/tipc_link_rcv()/tipc_link_timeout()`, `tipc_link_fsm_evt()`, gap-ack support, backlog/window control, broadcast init/ack/nack handlers, and crypto-aware `tipc_link_mss()`.
- Dependencies/integration: heavily coupled to broadcast code, bearer MTU, monitor subsystem, discovery, socket wakeups, name distribution, tracepoints, and optional crypto (`MSG_CRYPTO` handling plus `EMSG_OVERHEAD` sizing).
- Risks: this is high-complexity transport logic with many interacting queues (`transmq`, `backlogq`, `deferdq`, `wakeupq`, failover queues); backward-compatibility branches for peers lacking newer capabilities widen the state space; retransmission failure detection and gap-ack handling are especially error-prone.
- Study notes: unicast and broadcast links share machinery but keep distinct roles (`bc_sndlink` vs `bc_rcvlink`); protocol `STATE_MSG` piggybacks monitor data and gap-ack blocks; `tipc_link_reset()` is a full transport-state scrub, not just an FSM change.

## `sources/bpf-next/net/tipc/link.h`
- Purpose: exported link-layer API and constants.
- Important symbols/config: FSM event constants, return event bits (`TIPC_LINK_UP_EVT`, `TIPC_LINK_DOWN_EVT`, `TIPC_LINK_SND_STATE`), `MAX_PKT_DEFAULT`, and the public entry points for creation, transmit/receive, timeout, broadcast sync, tunneling, and parameter updates.
- Dependencies/integration: included by node/bearer/netlink code that drives link lifecycle and needs access to stats and tuning hooks.
- Risks: many helpers assume caller-side locking/serialization not described in this header; API breadth reflects the link layer’s centrality and makes misuse easier.
- Study notes: crypto is only indirectly exposed here via `tipc_link_mss()` and receive-path behavior in the `.c` file.

## `sources/bpf-next/net/tipc/monitor.c`
- Purpose: distributed peer-monitoring subsystem that maintains per-bearer peer/domain views and feeds monitoring data into link protocol messages.
- Important symbols/config: `struct tipc_mon_domain`, `struct tipc_peer`, `struct tipc_monitor`; sizing rules `MAX_MON_DOMAIN`, `MON_TIMEOUT`, `dom_size()`; state APIs `tipc_mon_peer_up/down()`, `tipc_mon_prep()`, `tipc_mon_rcv()`, `tipc_mon_get_state()`.
- Dependencies/integration: bound to `tipc_net()->monitors[bearer_id]`; link state messages carry serialized monitor domain records; netlink export functions expose monitor and peer state.
- Risks: correctness depends on circular ordered peer list maintenance, endian conversions of packed domain records, and subtle “head/local/probing” role assignment; monitoring can downgrade to inactive/full-mesh behavior based on threshold, which changes semantics.
- Study notes: local domain size is roughly square-root of cluster size; `tipc_mon_prep()` sends either a full cached domain or a short ack-only record; repeated peer-down reports (`down_cnt`) are used to decide when a peer should force link reset.

## `sources/bpf-next/net/tipc/monitor.h`
- Purpose: public monitor API and cached per-link monitor state definition.
- Important symbols/config: `struct tipc_mon_state` with `list_gen`, `peer_gen`, `acked_gen`, and bitfields `monitoring/probing/reset/synched`; APIs for create/delete, peer up/down, prep/receive, threshold get/set, and netlink export.
- Dependencies/integration: link code caches this state per peer/link and uses it to decide whether to probe, include monitor payloads, or force resets.
- Risks: bitfield state is compact but easy to misread; callers must keep state synchronized across link resets and bearer changes.
- Study notes: `tipc_max_domain_size` is exported so link protocol code can size protocol-message payload buffers conservatively.
