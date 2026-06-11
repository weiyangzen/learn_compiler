## `sources/bpf-next/net/netfilter/nf_nat_sip.c`
Purpose: NAT helper for SIP signaling and SDP payload rewriting. It rewrites SIP URIs/headers and SDP address/port fields so conntrack/NAT expectations stay aligned with translated endpoints, for both IPv4 and IPv6.

Important symbols/configuration:
- `nat_helper_sip`, `sip_nat`, `sip_hooks`: registration objects that bind SIP NAT helper behavior into conntrack/NAT hook infrastructure.
- `mangle_packet()`: central TCP/UDP payload rewrite wrapper; recalculates offsets relative to L4 header and refreshes `*dptr`/`*datalen` after modification.
- `sip_sprintf_addr()` / `sip_sprintf_addr_port()`: protocol-aware string formatting, including IPv6 bracket handling.
- `nf_nat_sip()`: main SIP message mangler; handles request URI, topmost `Via`, `maddr=`, `received=`, `rport=`, `Contact`, `From`, `To`, and Cisco `forced_dport` reply-port fixup.
- `nf_nat_sip_expect()` / `nf_nat_sip_expected()`: mutate expectations for related SIP signaling/media flows and apply NAT setup on realized child connections.
- SDP helpers: `mangle_content_len()`, `mangle_sdp_packet()`, `nf_nat_sdp_addr()`, `nf_nat_sdp_port()`, `nf_nat_sdp_session()`, `nf_nat_sdp_media()`.

Dependencies:
- Conntrack/NAT core: `nf_ct_get`, `nf_nat_setup_info`, `nf_nat_exp_find_port`, `nf_ct_expect_related`, `nf_ct_unexpect_related`, `nf_ct_seqadj_set`.
- SIP parser helpers from `nf_conntrack_sip`: `ct_sip_parse_*`, `ct_sip_get_*`.
- Transport-specific manglers: `__nf_nat_mangle_tcp_packet`, `nf_nat_mangle_udp_packet`.

Integration role:
- Exposes a `struct nf_nat_sip_hooks` table through global RCU pointer `nf_nat_sip_hooks`; conntrack SIP code can call back into these NAT transformations.
- Registers/unregisters both NAT helper and expectation callback during module init/exit.

Risks:
- Offset-sensitive logic is fragile; every payload rewrite must refresh pointers and adjust content length, especially for TCP sequence tracking.
- SIP/SDP parsing is best-effort and selective; malformed but partially parseable payloads may skip rewriting or cause drop on failed mangle.
- Expectation pairing in `nf_nat_sip_expected()` depends on matching saved tuples under `nf_conntrack_expect_lock`; subtle tuple mismatches can affect SRC NAT setup.

Study notes:
- Track the dataflow `parse -> map_addr/mangle_packet -> seq/content-length adjustment`.
- `forced_dport` is a special-case compatibility knob carried in `nf_ct_sip_master`.
- Media expectation handling tries to preserve RTP/RTCP adjacent ports, falling back across even ports until a free pair is found.

## `sources/bpf-next/net/netfilter/nf_nat_tftp.c`
Purpose: Minimal NAT helper for TFTP. It does not rewrite payloads; it installs a conntrack expectation for the upcoming server reply/data channel so NAT follows the master flow.

Important symbols/configuration:
- `nat_helper_tftp`: NAT helper registration object.
- `help()`: fills `exp->saved_proto.udp.port` from the master’s original source port, sets `exp->dir = IP_CT_DIR_REPLY`, assigns `exp->expectfn = nf_nat_follow_master`, and registers the expectation.
- `nf_nat_tftp_hook`: global hook pointer set through RCU in init/fini.

Dependencies:
- Conntrack expectation APIs: `nf_ct_expect_related`, `nf_ct_helper_log`.
- TFTP conntrack declarations from `nf_conntrack_tftp.h`.
- Generic NAT follow-master callback `nf_nat_follow_master`.

Integration role:
- Serves as the NAT-side companion to TFTP conntrack helper logic via `nf_nat_tftp_hook`.
- Module lifecycle is just register helper + publish hook, then clear hook + unregister on exit.

Risks:
- Very narrow behavior: if expectation install fails, packet is dropped immediately.
- Assumes the master tuple/source port is the correct basis for related-flow NAT following; there is no protocol payload validation here.

Study notes:
- This file is a good contrast with SIP: TFTP NAT handling is expectation-only, with no packet text mangling.
- `BUG_ON(nf_nat_tftp_hook != NULL)` shows the design assumption of a single active backend.

## `sources/bpf-next/net/netfilter/nf_queue.c`
Purpose: Core packet queuing path for Netfilter `NFQUEUE`. It packages an skb plus hook-state metadata into `nf_queue_entry`, preserves routing/socket/device references, and hands it to the registered queue backend.

Important symbols/configuration:
- `nf_queue_handler`: single global RCU-protected backend registration point.
- `nf_register_queue_handler()` / `nf_unregister_queue_handler()`: export the modular queue backend interface.
- `nf_queue_entry_get_refs()` / `nf_queue_entry_release_refs()` / `nf_queue_entry_free()`: lifetime management for socket/device references, including bridge physdev refs.
- `nf_ip_saveroute()` / `nf_ip6_saveroute()`: capture reroute keys for local-out IPv4/IPv6 packets.
- `__nf_queue()`: allocates and populates `nf_queue_entry`, forces dst retention, saves routing context, and calls `qh->outfn(entry, queuenum)`.
- `nf_queue()`: top-level verdict handler; maps `NF_VERDICT_QBITS`, handles queue-bypass, and frees skb on hard failure.

Dependencies:
- Netfilter internal structures from `nf_internals.h`.
- Backend contract `struct nf_queue_handler` with `outfn` and `nf_hook_drop`.
- Routing/socket helpers: `skb_dst_force`, `skb_sk_is_prefetched`, `sock_edemux`, `dev_hold/dev_put`, bridge helpers.

Integration role:
- This is infrastructure beneath nfnetlink_queue or any other queue backend; it does not implement userspace transport itself.
- It bridges normal hook verdict processing and deferred reinjection via `nf_reinject()` handled elsewhere.

Risks:
- Refcount correctness is central; failure to acquire or release socket/device refs would cause leaks or use-after-free.
- Queue semantics degrade to drop when no handler is registered unless `NF_VERDICT_FLAG_QUEUE_BYPASS` is set.
- Route snapshotting only captures some local-out fields; consumers must understand reroute expectations.

Study notes:
- Read this with the definition of `struct nf_queue_entry` and reinjection logic for the full lifecycle.
- The `skb_sk_is_prefetched()` path is subtle: it upgrades unrefcounted socket ownership before queueing.

## `sources/bpf-next/net/netfilter/nf_sockopt.c`
Purpose: Registry and dispatch layer for Netfilter-specific socket options. It lets subsystems register protocol-family-specific `set`/`get` opt ranges and routes userspace sockopt calls to the correct module.

Important symbols/configuration:
- Global registry protected by `nf_sockopt_mutex` and `nf_sockopts` list.
- `overlap()`: checks exclusive numeric range collisions.
- `nf_register_sockopt()`: rejects overlapping `[set_optmin,set_optmax)` or `[get_optmin,get_optmax)` ranges for the same `pf`.
- `nf_unregister_sockopt()`: removes an ops block from the list.
- `nf_sockopt_find()`: scans registry, grabs module ref via `try_module_get`, and returns the handler covering the requested value/range.
- `nf_setsockopt()` / `nf_getsockopt()`: thin dispatch wrappers that call `ops->set`/`ops->get` and then `module_put`.

Dependencies:
- `struct nf_sockopt_ops` from netfilter headers, including function pointers, owner module, protocol family, and numeric range definitions.
- Standard kernel module refcounting and mutex/list APIs.

Integration role:
- Acts as shared plumbing for netfilter modules exposing sockopts to userspace.
- Enforces non-overlapping numeric ownership per address family to avoid ambiguous dispatch.

Risks:
- Range logic is exclusive on upper bounds; incorrect module registrations can silently miss intended values.
- `nf_sockopt_find()` takes a module reference before final range match within a same-`pf` entry and drops it if not chosen; registration code must keep `owner` valid.
- No namespace-aware registry here; behavior is global within the kernel instance.

Study notes:
- Important to read the caller side in protocol stack sockopt handling to see where `pf` and `val` originate.
- The `sk` parameter is unused in lookup but passed through to handlers, so subsystem policy lives in registered callbacks.

## `sources/bpf-next/net/netfilter/nf_synproxy_core.c`
Purpose: Core SYNPROXY implementation for IPv4 and IPv6. It parses TCP options, encodes SYN cookies/timestamp cookies, synthesizes SYN/SYN-ACK/ACK packets, adjusts conntrack sequence/timestamp translation, exposes per-net stats, and registers netfilter hooks.

Important symbols/configuration:
- `synproxy_net_id`, `synproxy_net_ops`: per-net namespace state registration.
- `synproxy_parse_options()`: parses TCP options into `struct synproxy_options`, capturing MSS, window scale, timestamp, SACK-permitted.
- `synproxy_options_size()` / `synproxy_build_options()`: serialize the selected option set back into TCP header options.
- `synproxy_init_timestamp_cookie()` / `synproxy_check_timestamp_cookie()`: encode/decode extra SYNPROXY state into low bits of timestamp fields.
- `synproxy_tstamp_adjust()`: rewrites TCP timestamp option values in-flight based on `nf_conn_synproxy.tsoff` and updates checksum.
- Per-net init: allocates conntrack template (`nf_ct_tmpl_alloc`), adds seqadj and synproxy extensions, allocates percpu stats, and creates `/proc/net/stat/synproxy` if enabled.
- Packet synthesis helpers:
  - IPv4: `synproxy_build_ip`, `synproxy_send_tcp`, `synproxy_send_client_synack`, `synproxy_send_server_syn`, `synproxy_send_server_ack`, `synproxy_send_client_ack`.
  - IPv6 equivalents mirror the above with route lookup via `nf_ip6_route` and `xfrm_lookup`.
- Hook handlers `ipv4_synproxy_hook()` / `ipv6_synproxy_hook()`: state-machine logic keyed off conntrack TCP state (`CLOSE`, `SYN_SENT`, `SYN_RECV`) to validate cookie ACKs, reopen flows, initialize seqadj, and steal/drop packets as needed.
- Hook registration helpers: `nf_synproxy_ipv4_init/fini`, `nf_synproxy_ipv6_init/fini`.

Dependencies:
- Heavy coupling to conntrack TCP state and extensions: `nfct_synproxy`, `nf_ct_seqadj_init`, `nf_conntrack_event_cache`, `nfct_seqadj_ext_add`, `nfct_synproxy_ext_add`.
- SYN cookie helpers: `__cookie_v4_init_sequence`, `__cookie_v4_check`, `nf_ipv6_cookie_init_sequence`, `nf_cookie_v6_check`.
- IPv4/IPv6 output and routing APIs, plus procfs/seq_file for stats.

Integration role:
- Provides the engine used by nftables SYNPROXY expression support, as stated in module description.
- Hooks at `NF_INET_LOCAL_IN` and `NF_INET_POST_ROUTING` just before conntrack confirm, allowing it to interpose on handshake packets and maintain translation state.

Risks:
- TCP option parsing/building must stay wire-compatible; malformed options mostly terminate parsing conservatively, but mistakes here break handshakes.
- Timestamp cookie encoding uses low bits of timestamps; interoperability depends on peers tolerating those semantics.
- Sequence/timestamp adjustment bugs would desynchronize proxied connections in hard-to-debug ways.
- IPv4 and IPv6 paths are largely duplicated; behavior drift between the two implementations is a maintenance risk.

Study notes:
- The core handshake flow is: client SYN observed by rules elsewhere -> SYN/ACK cookie sent -> client ACK validated -> synthetic server SYN sent -> server SYN/ACK reflected into ACK/client ACK pair -> seqadj/tsoff established.
- The percpu stats file reports `syn_received`, `cookie_invalid`, `cookie_valid`, `cookie_retrans`, `conn_reopened`; useful for understanding runtime behavior.
- `snet->tmpl` is a prebuilt confirmed conntrack template used when synthesizing the server-facing SYN.
