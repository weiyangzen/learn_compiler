## `sources/bpf-next/net/sctp/input.c`
Purpose: ingress path for SCTP packets, association/endpoint lookup, backlog handoff, ICMP/ICMPv6-shared error lookup helpers, and hash-table management for endpoints/transports.

- `sctp_rcv()` is the main IP-layer entrypoint. It validates packet type/length, linearizes when needed, verifies CRC unless disabled/GSO, resolves AF via `ipver2af()`, rejects non-unicast addresses, looks up an association or endpoint, handles OOTB packets, runs XFRM/filter checks, chunkifies the skb, and either queues to socket backlog or pushes directly to the SCTP input queue.
- Key lookup helpers are `__sctp_rcv_lookup()`, `__sctp_rcv_lookup_harder()`, `__sctp_rcv_init_lookup()`, `__sctp_rcv_walk_lookup()`, and `__sctp_rcv_asconf_lookup()`. They implement RFC-driven fallback matching for INIT/INIT-ACK, AUTH, and ASCONF when the 4-tuple alone is insufficient.
- `sctp_backlog_rcv()` and `sctp_add_backlog()` preserve association/endpoint lifetime while skbs sit on backlog by holding either `sctp_transport` or `sctp_endpoint` refs.
- ICMP handling is split across shared helpers: `sctp_err_lookup()` validates verification tags against the encapsulated SCTP header; `sctp_icmp_frag_needed()`, `sctp_icmp_redirect()`, `sctp_icmp_proto_unreachable()`, and `sctp_v4_err_handle()` translate network errors into PMTU, redirect, abort, or soft/hard socket error behavior.
- Hash integration: endpoint hashing uses `sctp_ep_hashtable` with reuseport-aware selection; transport lookup uses an `rhltable` keyed by peer address + local port + netns (`sctp_hash_params`, `sctp_addrs_lookup_transport()`).
- Dependencies: heavy use of socket locking (`bh_lock_sock`), RCU/rhashtable APIs, XFRM, reuseport, skb helpers, SCTP state machine/data structures, and per-net SCTP stats.
- Risks: refcount discipline is subtle around backlog/relookup paths; `rcvr = asoc ? &asoc->base : &ep->base` assumes endpoint lookup succeeds when association lookup fails; “harder” lookup intentionally rejects SCTP GSO frames; ICMP processing depends on strict vtag validation and can silently drop ambiguous control traffic.
- Study notes: this file is the best map for inbound packet ownership transitions: skb -> chunk -> inqueue/backlog -> state machine. Also note the division between endpoint hash lookup and transport rhashtable lookup.

## `sources/bpf-next/net/sctp/inqueue.c`
Purpose: per-association/endpoint inbound chunk queue, converting queued skbs/bundles into chunk-by-chunk state-machine consumables.

- `sctp_inq_init()` sets up `in_chunk_list`, `in_progress`, and a work item used as a direct callback holder rather than scheduled work.
- `sctp_inq_push()` appends a received chunk, drops immediately if receiver is dead, updates per-association `ipackets`, and invokes the top-half handler via `q->immediate.func()` synchronously.
- `sctp_inq_pop()` is the core parser. It advances within bundled packets, handles `head_skb` / frag-list / GSO-marked SCTP frames, restores control block fields for frag children, computes `chunk_hdr`/`chunk_end`, marks `singleton`, `end_of_packet`, or `pdiscard`, and returns one logical chunk at a time.
- `sctp_inq_peek()` exposes the next chunk header only when the current packet still has another valid chunk.
- Dependencies: skb fragment chaining, GSO SCTP metadata, `SCTP_INPUT_CB`, list primitives, and SCTP chunk lifetime helpers.
- Integration role: this is the bridge between low-level packet reception and higher-level SCTP state-machine chunk processing.
- Risks: `q->immediate.func` must be installed before push traffic arrives; malformed chunk lengths fall through into `pdiscard`/drop behavior later; GSO “cover letter” handling is easy to get wrong because the real payload may live entirely in `frag_list`.
- Study notes: the distinction between `chunk->skb`, `chunk->head_skb`, and `queue->in_progress` is central to understanding bundled-chunk iteration.

## `sources/bpf-next/net/sctp/ipv6.c`
Purpose: IPv6-specific SCTP AF/PF implementation, IPv6 transmit/routing/error handling, address conversion/validation, socket registration, and inet6 notifier integration.

- Registration objects are `sctp_af_inet6`, `sctp_pf_inet6`, `sctpv6_protocol`, and the two `inet_protosw` entries for `SOCK_SEQPACKET` and `SOCK_STREAM`.
- `sctp_v6_xmit()` sends native SCTP over IPv6 or UDP-encapsulated SCTP when `encap_port`/`udp_port` are set; it sets ECN state, PMTUD behavior, and GSO UDP tunnel checksum flags as needed.
- `sctp_v6_get_dst()` is the major routing helper. It builds a `flowi6`, performs route lookup, validates returned source addresses against the association bind-address list, and falls back to scanning bound IPv6 source addresses for the best usable route.
- Error handling mirrors IPv4: `sctp_v6_err_handle()`, `sctp_v6_err()`, and `sctp_udp_v6_err()` translate ICMPv6 into PMTU updates, proto-unreachable abort semantics, redirects, and user-visible socket errors.
- Address helpers cover skb/socket/parameter conversion (`sctp_v6_from_skb`, `sctp_v6_from_sk`, `sctp_v6_from_addr_param`, `sctp_v6_to_addr_param`, `sctp_v6_to_sk_*`), comparison with v4-mapped-v6 support (`__sctp_v6_cmp_addr`, `sctp_v6_cmp_addr`), scope classification, availability checks, and user-space formatting with optional v4 mapping.
- `sctp_inet6addr_event()` maintains the per-net local IPv6 SCTP address list and queues ASCONF management events.
- Dependencies: IPv6 routing/options/flowlabel APIs, UDP tunnel APIs, inet6 socket ops, notifier chains, RCU, and SCTP generic PF/AF registration.
- Risks: link-local scope handling is delicate (`sin6_scope_id` is compared/propagated in multiple places); v4-mapped-v6 behavior depends on `ipv6_only_sock`; route selection has several fallback branches and releases dsts manually.
- Study notes: compare this with IPv4 in `protocol.c`; the PF/AF tables are parallel, but IPv6 adds source-address selection complexity and v4-mapped-v6 normalization.

## `sources/bpf-next/net/sctp/objcnt.c`
Purpose: debug-only object allocation counters exported through procfs.

- `SCTP_DBG_OBJCNT(...)` instantiates counters for sockets, endpoints, transports, associations, bind addresses/buckets, chunks, addr records, datamsg objects, and keys.
- `sctp_dbg_objcnt[]` is the printable registry that maps labels to atomics.
- `sctp_objcnt_seq_*` implements a simple `seq_file` iterator over the fixed counter array.
- `sctp_dbg_objcnt_init()` creates `/proc/net/sctp/sctp_dbg_objcnt` under the per-net SCTP proc directory.
- Dependencies: procfs/seq_file and macros/types from `net/sctp/sctp.h`.
- Integration role: observability only; no protocol behavior changes.
- Risks: none in fast path, but visibility depends on other codepaths actually instrumenting alloc/free sites with the matching macros.
- Study notes: useful when tracking leaks or lifecycle mismatches alongside the transport/endpoint refcount-heavy code in `input.c` and `outqueue.c`.

## `sources/bpf-next/net/sctp/offload.c`
Purpose: SCTP GRO/GSO offload registration and segmentation logic for IPv4/IPv6.

- `sctp_gso_segment()` validates SCTP GSO skbs, strips the SCTP common header for segmentation, fast-paths trusted GSO layouts via `skb_gso_ok()`, otherwise calls `skb_segment()`, then recomputes SCTP CRCs in software when hardware `NETIF_F_SCTP_CRC` is unavailable.
- `sctp_gso_make_checksum()` forces checksum metadata into a state suitable for SCTP CRC generation and UDP-tunnel checksum compatibility.
- `sctp_offload` and `sctp6_offload` register identical `.gso_segment` callbacks for `IPPROTO_SCTP`.
- `sctp_offload_init()` installs IPv4 and IPv6 offload handlers, with rollback if the IPv6 registration fails.
- Dependencies: generic net offload APIs, skb GSO metadata, SCTP checksum helpers.
- Integration role: supports large outbound SCTP packets assembled in `output.c` and emitted by AF-specific xmit paths.
- Risks: segmentation logic depends on precise skb layout assumptions; packets from untrusted sources can reach the `skb_gso_ok()` path, so the code explicitly resets `gso_segs`.
- Study notes: this file pairs with `output.c`’s GSO packet assembly; one builds large logical SCTP packets, this file splits them for devices/stacks that need segmentation.

## `sources/bpf-next/net/sctp/output.c`
Purpose: packet-level outbound assembly and transmission, including chunk bundling, PMTU/GSO decisions, AUTH/SACK/PAD auto-bundling, checksum setup, and transport handoff.

- `sctp_packet_init()`, `sctp_packet_config()`, and `sctp_packet_reset()` manage per-transport packet assembly state such as `max_size`, `overhead`, `vtag`, bundle flags, and PMTU/route freshness.
- `sctp_packet_append_chunk()` is the public bundling entrypoint. For DATA it first checks congestion/window/Nagle via `sctp_packet_can_append_data()`, then opportunistically inserts AUTH (`sctp_packet_bundle_auth()`), SACK (`sctp_packet_bundle_sack()`), and PAD for PLPMTUD probes (`sctp_packet_bundle_pad()`).
- `__sctp_packet_append_chunk()` enforces size/auth-key compatibility (`sctp_packet_will_fit()`), updates packet flags (`has_data`, `has_sack`, `has_auth`, `has_cookie_echo`), timestamps DATA for RTT/retransmission, and links chunks into `packet->chunk_list`.
- `sctp_packet_pack()` serializes queued chunks into one skb or a frag-list GSO skb, computes HMAC for AUTH chunks, and sets either software CRC or checksum-offload metadata.
- `sctp_packet_transmit()` allocates the skb, writes the SCTP common header, chooses IP fragmentation vs SCTP GSO based on `pathmtu`, `ipfragok`, PLPMTUD state, and device support, starts autoclose timers, and calls the AF-specific transmit function.
- Dependencies: transport PMTU/path cache, AUTH/HMAC helpers, ECN, GSO/frags, socket memory accounting, and SCTP chunk metadata such as TSN/stream assignment.
- Integration role: this is the last SCTP-specific stage before IPv4/IPv6 transmission.
- Risks: packet sizing has several ceilings (`pathmtu`, `packet->max_size`, cwnd-based burst limits); AUTH-key mismatch forces packet flush; non-data/control chunk lifetime differs after packing, so ownership bugs here are costly.
- Study notes: read together with `outqueue.c`; `outqueue` decides what to send and when, `output` decides how it fits into packets.

## `sources/bpf-next/net/sctp/outqueue.c`
Purpose: association-level outbound queueing, retransmission scheduling, control/data flush ordering, SACK processing, PR-SCTP abandonment, and transport/cwnd-aware send selection.

- Queue structure is initialized by `sctp_outq_init()`. It maintains unsent data, control chunks, retransmit queue, sacked queue, abandoned queue, and scheduler state.
- `sctp_outq_tail()` classifies incoming chunks into data vs control queues and flushes immediately unless corked.
- `sctp_outq_flush()` is the top-level send engine. It first sends control chunks (`sctp_outq_flush_ctrl()`), then retransmissions (`sctp_outq_flush_rtx()` / `__sctp_outq_flush_rtx()`), then new DATA (`sctp_outq_flush_data()`), and finally transmits any per-transport assembled packets (`sctp_outq_flush_transports()`).
- `sctp_outq_select_transport()` chooses the transport for each chunk, honoring explicit chunk transport, ASCONF/heartbeat exceptions, and active-path fallback.
- Retransmission logic: `sctp_retransmit_mark()` moves eligible DATA from transmitted queues into the retransmit queue, updating rwnd/outstanding bytes/RTT state; `sctp_retransmit()` lowers cwnd as appropriate and may trigger FWD-TSN generation for PR-SCTP.
- SACK processing is centered in `sctp_outq_sack()`, `sctp_check_transmitted()`, `sctp_mark_missing()`, and `sctp_acked()`. These free cumulatively acked data, track gap-acked/newly-acked TSNs, restart/stop T3 timers, update rwnd/unack_data, drive fast retransmit, and implement SFR-CACC changeover rules.
- PR-SCTP support includes `sctp_prsctp_prune_sent()`, `sctp_prsctp_prune_unsent()`, and `sctp_generate_fwdtsn()`, which move abandoned chunks aside and generate FWD-TSN chunks carrying stream skip state.
- Dependencies: stream scheduler hooks, transport timers/cwnd logic, output packet assembly, TSN arithmetic, per-association stats, and tracepoints.
- Risks: this file is state-dense and timer-heavy; correctness depends on keeping `outstanding_bytes`, `flight_size`, retransmit lists, and scheduler queues synchronized under all ack/retransmit/abandon paths.
- Study notes: this is the main congestion-control and reliability core visible in the subset. The SACK path is especially important for understanding retransmission and rwnd evolution.

## `sources/bpf-next/net/sctp/primitive.c`
Purpose: thin wrappers that turn user-level SCTP primitives into state-machine events.

- The `DECLARE_PRIMITIVE(name)` macro generates `sctp_primitive_<NAME>()` functions that package `event_type`, primitive subtype, current association state, and endpoint pointer, then call `sctp_do_sm(..., GFP_KERNEL)`.
- Visible primitives are `ASSOCIATE`, `SHUTDOWN`, `ABORT`, `SEND`, `REQUESTHEARTBEAT`, `ASCONF`, and `RECONF`.
- Dependencies: the generic SCTP state machine (`sctp_do_sm`) and subtype/event encoding macros.
- Integration role: socket-layer operations eventually funnel user intent into these wrappers rather than mutating association state directly.
- Risks: logic is intentionally absent here; behavior depends entirely on the downstream state machine, so these wrappers are only as safe as their caller-supplied `asoc`/`arg`.
- Study notes: useful as an index of high-level protocol operations exposed to the rest of the stack.

## `sources/bpf-next/net/sctp/proc.c`
Purpose: procfs observability for SCTP stats, endpoints, associations, and remote addresses.

- `sctp_snmp_list[]` defines exported MIB counters; `sctp_snmp_seq_show()` aggregates per-cpu stats into `/proc/net/sctp/snmp`.
- `sctp_seq_dump_local_addrs()` and `sctp_seq_dump_remote_addrs()` format bound and peer addresses, marking primaries with `*`.
- `sctp_eps_seq_*` walks the endpoint hash table and prints endpoint/socket/type/state/local-port/uid/inode/local-addresses for `/proc/net/sctp/eps`.
- `sctp_transport_seq_*` uses an rhashtable iterator wrapper (`struct sctp_ht_iter`) to walk transports safely for both `/proc/net/sctp/assocs` and `/proc/net/sctp/remaddr`.
- `sctp_assocs_seq_show()` prints per-association state, queues, IDs, ports, address lists, heartbeat/stream/retransmit settings, and socket memory counters.
- `sctp_remaddr_seq_show()` prints remote-address-level heartbeat, RTO, retransmit, and state data.
- `sctp_proc_init()` creates the per-net `/proc/net/sctp` subtree and all entries.
- Dependencies: seq_file, procfs, net namespace helpers, endpoint hash table, transport iterator helpers, and SCTP AF address printers.
- Risks: proc iteration mixes RCU, hash locks, and transport refcounting; formatted output assumes primary transport/address pointers are present.
- Study notes: good runtime inspection surface for validating the control/data structures managed by `protocol.c`, `input.c`, and `outqueue.c`.

## `sources/bpf-next/net/sctp/protocol.c`
Purpose: core SCTP module/bootstrap for IPv4 plus common global initialization, per-net defaults, address-list management, UDP encapsulation sockets, AF/PF registration, and module lifecycle.

- Global setup includes `sctp_globals`, association IDR/lock, object caches (`sctp_chunk_cachep`, `sctp_bucket_cachep`), memory sysctls, endpoint/bind/transport hash tables, and per-cpu socket counters.
- IPv4 AF/PF implementation lives here: address conversion/validation/comparison helpers, route/source selection (`sctp_v4_get_dst`, `sctp_v4_get_saddr`), transmit path `sctp_v4_xmit()`, PF callbacks (`sctp_pf_inet`), AF callbacks (`sctp_af_inet`), socket ops, and IPv4 protocol registration via `sctp_protocol`.
- `sctp_get_local_addr_list()`, `sctp_free_local_addr_list()`, and `sctp_copy_local_addr_list()` manage per-net cached local addresses used for binding/INIT advertisement.
- Address-change handling uses `sctp_inetaddr_event()` plus the address wait queue (`sctp_addr_wq_mgmt()`, `sctp_addr_wq_timeout_handler()`) to batch auto-ASCONF reactions for bound-all endpoints.
- `sctp_ctl_sock_init()` creates a per-net control socket used for OOTB handling.
- UDP encapsulation support is in `sctp_udp_sock_start()` / `sctp_udp_sock_stop()`, wiring SCTP-over-UDP receive/error handlers into tunnel sockets for IPv4 and optionally IPv6.
- Per-net defaults are established in `sctp_defaults_init()`: RTO ranges, cookie/auth/ADDIP/PR-SCTP/RECONF/ECN defaults, PMTU/autoclose/scope/UDP encapsulation settings, procfs/sysctl/MIB init, and local-address list setup.
- Module init/exit (`sctp_init()`, `sctp_exit()`) order protocol registration carefully across caches, hash tables, sysctls, per-net subsystems, IPv4/IPv6 PFs, protosw entries, control sockets, packet protocols, and offload.
- Dependencies: broad kernel networking surface including IPv4/IPv6 stacks, netns/pernet ops, route lookup, sysctl, procfs, UDP tunnels, ECN/DSCP helpers, and the SCTP subsystem’s internal registries.
- Risks: initialization/rollback ordering is complex; address wait-queue behavior can be surprising under rapid address churn; AF/PF registries are singleton-like globals and rely on disciplined init/exit sequencing.
- Study notes: this is the architectural anchor for the subset. It defines the per-net SCTP environment and registers the IPv4 half of the address-family abstraction that `ipv6.c` completes.
