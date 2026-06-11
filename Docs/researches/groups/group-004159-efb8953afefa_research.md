## `sources/bpf-next/net/xfrm/Kconfig`
- Purpose: declares build-time feature switches for the XFRM/IPsec subsystem and optional user ABI, interface, algorithm, PF_KEY, IPComp, IPTFS, and ESP-in-TCP support.
- Important configuration: `XFRM` is the core bool gated by `INET`; `XFRM_ALGO` pulls crypto primitives; `XFRM_USER` exposes netlink config; `XFRM_USER_COMPAT` adds compat netlink ABI; `XFRM_INTERFACE`, `XFRM_MIGRATE`, `XFRM_STATISTICS`, `XFRM_IPTFS`, and `XFRM_ESPINTCP` gate major implementation files.
- Dependency shape: many options `select` crypto backends and `XFRM`; `XFRM_INTERFACE` also requires `IPV6`; `XFRM_USER_COMPAT` depends on compat alignment/unaligned-access support.
- Integration role: this file controls which net/xfrm objects are compiled and which user/kernel ABIs exist at runtime.
- Risks/study notes: Kconfig help text documents deprecated PF_KEY and partial/experimental-feeling features like IPTFS; when tracing behavior, first confirm which symbols are enabled because many codepaths are fully compiled out.

## `sources/bpf-next/net/xfrm/Makefile`
- Purpose: maps Kconfig symbols to concrete XFRM object files and module composition.
- Important build logic: `obj-$(CONFIG_XFRM)` brings in the core pipeline (`xfrm_policy`, `xfrm_state`, `xfrm_input`, `xfrm_output`, `xfrm_device`, `xfrm_nat_keepalive`, etc.); optional files are added for algorithms, user ABI, compat, IPComp, interface, IPTFS, and ESP-in-TCP.
- BPF-specific detail: `xfrm_interface_bpf.o` is only linked when `CONFIG_XFRM_INTERFACE` is enabled and BTF debug info is present, with separate handling for built-in vs module builds; `xfrm_state_bpf.o` depends on `CONFIG_DEBUG_INFO_BTF`.
- Integration role: this is the concrete wiring between Kconfig feature selection and the runtime subsystem surface.
- Risks/study notes: interface BPF helpers silently disappear without BTF config, so feature availability is not just `CONFIG_XFRM_INTERFACE`; verify build mode and debug-info config when studying helper registration.

## `sources/bpf-next/net/xfrm/espintcp.c`
- Purpose: implements ESP-in-TCP as a TCP ULP, splitting inbound TCP byte streams into ESP payloads versus IKE/non-ESP control messages and wrapping outbound writes with the 2-byte length framing.
- Important symbols: `espintcp_rcv` parses framed messages and dispatches to `handle_nonesp` or `handle_esp`; `espintcp_parse` is the `strparser` length callback; `espintcp_sendmsg` and `espintcp_recvmsg` replace socket ops; `espintcp_push_skb`/`espintcp_queue_out` expose outbound data-path helpers; `tcp_is_ulp_esp` is exported for detection.
- Dependencies: tightly coupled to `strparser`, TCP internals, `sk_msg`, `xfrm4_rcv_encap`/`xfrm6_rcv_encap`, and `espintcp_ctx`/helpers from `<net/espintcp.h>`.
- Integration role: dynamically swaps `sk->sk_prot`, `socket->ops`, and key callbacks in `espintcp_init_sk`, then restores/tears down via `espintcp_close`/`espintcp_destruct`; inbound ESP packets re-enter the normal XFRM receive path.
- Risks: heavy callback/proto replacement makes lifetime and concurrency correctness critical; partial-send state lives in `ctx->partial`, so `MSG_DONTWAIT`, `EAGAIN`, and workqueue-driven retries are subtle; `sk_user_data` incompatibility blocks sockmap use.
- Study notes: trace `build_protos`, `espintcp_push_msgs`, and the `encap_type == TCP_ENCAP_ESPINTCP` receive path together to understand how TCP framing is stripped before standard ESP handling resumes.

## `sources/bpf-next/net/xfrm/trace_iptfs.h`
- Purpose: defines tracepoints for IPTFS enqueue/dequeue, fragmentation, reorder/timer events, and SKB shape diagnostics.
- Important symbols: `TRACE_EVENT(iptfs_egress_recv)`, event classes `iptfs_ingress_preq_event`, `iptfs_ingress_postq_event`, `iptfs_timer_event`, and concrete events like `iptfs_enqueue`, `iptfs_no_queue_space`, `iptfs_first_fragmenting`, `iptfs_ingress_nth_add`, `iptfs_timer_expire`.
- Dependencies: consumes `struct xfrm_iptfs_data`, `struct sk_buff`, IP header helpers, and tracepoint infrastructure; included by `xfrm_iptfs.c` with `CREATE_TRACE_POINTS`.
- Integration role: gives observability into IPTFS queue pressure, fragment sharing/copying decisions, and timing behavior without changing fast-path logic.
- Risks/study notes: trace formatting touches low-level SKB internals such as page addresses and frag metadata, so it is diagnostic-only and tied closely to current memory layout expectations; useful first stop when validating reorder/aggregation behavior.

## `sources/bpf-next/net/xfrm/xfrm_algo.c`
- Purpose: central registry of IPsec-supported AEAD/auth/encryption/compression algorithms and lookup/probing helpers.
- Important symbols: static descriptor tables `aead_list`, `aalg_list`, `ealg_list`, `calg_list`; generic matcher `xfrm_find_algo`; exported lookup APIs `xfrm_*_get_byid`, `xfrm_*_get_byname`, `xfrm_aead_get_byname`, index accessors, `xfrm_probe_algs`, and PF_KEY support counters.
- Dependencies: uses Linux crypto capability probes (`crypto_has_aead`, `crypto_has_ahash`, `crypto_has_skcipher`, `crypto_has_acomp`) and PF_KEY SADB algorithm IDs.
- Integration role: validates algorithm names/IDs used by state setup and user APIs, and caches runtime availability in each descriptor’s `available` field.
- Risks: descriptor availability is mutable shared state with no explicit locking here; correctness depends on crypto layer probe semantics and on table metadata matching actual IPsec requirements.
- Study notes: the tables encode not just names but IV length, key-size bounds, truncation bits, and PF_KEY exposure, so this file is the ABI/negotiation reference point for supported transforms.

## `sources/bpf-next/net/xfrm/xfrm_compat.c`
- Purpose: translates XFRM netlink messages and attributes between native 64-bit kernel layout and 32-bit userspace compat layout.
- Important symbols: compat struct definitions mirroring XFRM UAPI with different alignment; `compat_msg_min` and `compat_policy`; translation helpers `xfrm_nlmsg_put_compat`, `xfrm_xlate64`, `xfrm_xlate32`, `xfrm_user_rcv_msg_compat`, `xfrm_alloc_compat`, `xfrm_user_policy_compat`; module registers `xfrm_translator`.
- Dependencies: relies on `xfrm_msg_min`, `xfrma_policy`, netlink parsing/put helpers, and the XFRM translator registration API.
- Integration role: sits on the user ABI boundary so that netlink requests/replies for SAs, policies, AE events, mappings, and IPTFS-related attrs remain usable from compat applications.
- Risks: highly sensitive to structure size/alignment and to enum growth; several `BUILD_BUG_ON` guards and explicit `XFRMA_MAX` checks show maintenance burden when new attrs/messages are added.
- Study notes: `XFRM_MSG_NEWSPDINFO` is a special case with a different attribute type space; this file is best read as two directional translators: kernel->compat reply building and compat->native request expansion.

## `sources/bpf-next/net/xfrm/xfrm_device.c`
- Purpose: implements XFRM hardware offload plumbing for states, policies, transmit preparation/resume, and netdevice lifecycle validation.
- Important symbols: `validate_xmit_xfrm`, `xfrm_dev_state_add`, `xfrm_dev_policy_add`, `xfrm_dev_offload_ok`, `xfrm_dev_resume`, `xfrm_dev_backlog`, plus notifier-driven `xfrm_api_check`, `xfrm_dev_down`, `xfrm_dev_unregister`.
- Dependencies: depends on `CONFIG_XFRM_OFFLOAD`, `xfrmdev_ops` callbacks on `struct net_device`, GSO helpers, softnet backlog, dst lookup, and state/policy flush helpers.
- Integration role: bridges generic XFRM state/policy logic with device-specific offload implementations, including fallback handling when crypto offload is unsupported or route/device changes invalidate assumptions.
- Risks: transmit path mutates SKB header pointers differently for transport/tunnel/BEET before calling device ops; GSO segmentation, replay/sequence overflow, and backlog resumption are easy failure points; policy offload only supports packet offload mode.
- Study notes: `validate_xmit_xfrm` is the key egress decision point, while `xfrm_dev_state_add` encodes user-facing offload admission rules and fallback semantics.

## `sources/bpf-next/net/xfrm/xfrm_hash.c`
- Purpose: allocates and frees XFRM hash tables with memory strategy chosen by table size and `hashdist`.
- Important symbols: `xfrm_hash_alloc` and `xfrm_hash_free`.
- Dependencies: uses `kzalloc`, `vzalloc`, and page allocator APIs; relies on external `hashdist` policy.
- Integration role: shared utility for XFRM tables that may need contiguous pages for smaller allocations and vmalloc/vzalloc for large distributed ones.
- Risks/study notes: allocation/free path must match exactly on the same `sz` and `hashdist` assumptions; simple file, but worth pairing with callers that size/hash state and policy tables.

## `sources/bpf-next/net/xfrm/xfrm_hash.h`
- Purpose: provides inline hash functions for XFRM addresses, selectors, SPIs, sequence numbers, and indexes across IPv4/IPv6.
- Important symbols: `__xfrm4_addr_hash`, `__xfrm6_addr_hash`, prefix helpers `__bits2mask32`, `__xfrm6_pref_hash`, selector/address hashers `__sel_hash`/`__addr_hash`, and table bucket helpers `__xfrm_dst_hash`, `__xfrm_src_hash`, `__xfrm_spi_hash`, `__xfrm_seq_hash`, `__idx_hash`.
- Dependencies: uses `xfrm_address_t`, `xfrm_selector`, socket families, and Jenkins hash helpers.
- Integration role: defines how SAs/policies/selectors are bucketed for lookup structures elsewhere in net/xfrm.
- Risks: selector hashing can return `hmask + 1` as a sentinel when prefix lengths are too short, so callers must treat that as invalid/non-bucket; prefix/hash behavior is integral to lookup performance and collision patterns.
- Study notes: IPv6 hashing mixes whole-word prefix hashing plus partial-word masking, so prefix-based policy lookup behavior is encoded here rather than in table code.

## `sources/bpf-next/net/xfrm/xfrm_inout.h`
- Purpose: tiny header utility layer for extracting inner IP metadata into `XFRM_MODE_SKB_CB` and reconstructing BEET headers.
- Important symbols: `xfrm4_extract_header`, `xfrm6_extract_header`, `xfrm6_beet_make_header`, `xfrm4_beet_make_header`.
- Dependencies: uses IPv4/IPv6 header helpers and `XFRM_MODE_SKB_CB`.
- Integration role: shared by input/output paths to preserve TOS/TTL/fragment/flow-label fields across encapsulation and decapsulation.
- Risks/study notes: these helpers are small but central to mode correctness; IPv6 versions are compiled out without `CONFIG_IPV6`, with `WARN_ON_ONCE` fallback.

## `sources/bpf-next/net/xfrm/xfrm_input.c`
- Purpose: core inbound XFRM pipeline handling SA lookup, replay checking, crypto completion, tunnel/transport decapsulation, GRO reinjection, and per-CPU transition queues.
- Important symbols: AF-info registry `xfrm_input_register_afinfo`/`unregister`; `secpath_set`; `xfrm_parse_spi`; decap helpers for BEET/tunnel/transport; `xfrm_input`; async resume `xfrm_input_resume`; transition queue helpers `xfrm_trans_queue_net`/`xfrm_trans_queue`; init `xfrm_input_init`.
- Dependencies: depends on `xfrm_state` lookup/replay/expire helpers, AF-specific callbacks, GRO cells, tunnel helpers, skb extensions, and optional offload status in `xfrm_offload`.
- Integration role: this is the main receive-side state machine. It identifies matching SAs, runs transform-specific `input`, updates lifetime/replay state, removes outer encapsulation, and hands the resulting packet either to GRO or AF-specific transport finish.
- Risks: `xfrm_input` is a dense multi-stage state machine with async restart modes (`encap_type -1/-2`), offload shortcuts, and nested SA processing; error paths must manage `dev_hold/dev_put`, secpath lifetime, and lock state precisely.
- Study notes: follow the control labels `process`, `resume`, `resume_decapped`, and the distinction between tunnel-mode decap versus transport-mode finish to understand the receive pipeline.

## `sources/bpf-next/net/xfrm/xfrm_interface_bpf.c`
- Purpose: exposes unstable TC-BPF kfuncs for reading and setting XFRM metadata on `skb`s used by XFRM interfaces.
- Important symbols: local `struct bpf_xfrm_info { u32 if_id; int link; }`; kfuncs `bpf_skb_get_xfrm_info` and `bpf_skb_set_xfrm_info`; BTF registration set `xfrm_interface_kfunc_set`; init hook `register_xfrm_interface_bpf`.
- Dependencies: requires BTF kfunc registration, `metadata_dst`, `xfrm_md_info`, and the global per-CPU `xfrm_bpf_md_dst`.
- Integration role: lets TC classifier programs attach XFRM routing metadata or read it back, complementing the virtual interface’s collect-metadata mode.
- Risks: explicitly marked unstable ABI; `bpf_skb_set_xfrm_info` refuses to overwrite existing metadata dst and lazily allocates global per-CPU metadata storage, so misuse can fail with `-EINVAL`/`-ENOMEM`.
- Study notes: the `dst_orig` preservation in `set` matters because later XFRM interface transmit code can restore the original routing destination.

## `sources/bpf-next/net/xfrm/xfrm_interface_core.c`
- Purpose: implements the `xfrm` virtual netdevice, its rtnetlink/lwtunnel control plane, and IPv4/IPv6 protocol hooks that route IPsec traffic through per-`if_id` interfaces.
- Important symbols: per-net registry `struct xfrmi_net`; interface lookup/linking (`xfrmi_hash`, `xfrmi_lookup`, `xfrmi_link`, `xfrmi_unlink`, `xfrmi_locate`); TX/RX path (`xfrmi_xmit`, `xfrmi_xmit2`, `xfrmi_rcv_cb`, `xfrmi_input`); link ops `xfrmi_link_ops`; protocol registrations `xfrmi_*_protocol`; init/fini `xfrmi_init`/`xfrmi_fini`.
- Dependencies: depends on netdevice, rtnetlink, lwtunnel, XFRM protocol registration APIs, metadata dst, routing, policy check, and optionally BPF helper registration.
- Integration role: maps XFRM state `if_id` to a virtual interface, enabling route-based IPsec and collect-metadata workflows; also provides lwtunnel encapsulation state carrying `if_id`/`link`.
- Risks: many moving pieces combine: per-net hashes, RCU lookup, metadata mode versus fixed `if_id`, recursive routing loop detection, PMTU/ICMP handling, and dual-stack protocol registration. `collect_md` is mutually exclusive with explicit `link/if_id`.
- Study notes: `xfrmi_rcv_cb` is the receive-side interface binding point after XFRM decap; `xfrmi_xmit2` is the transmit-side lookup that re-enters `xfrm_lookup_with_ifid`.

## `sources/bpf-next/net/xfrm/xfrm_ipcomp.c`
- Purpose: implements IPComp compression/decompression for XFRM using async compression (`acomp`) and page-backed scatterlists.
- Important symbols: per-SKB cb `ipcomp_skb_cb`; state `ipcomp_data`; request builder `ipcomp_setup_req`; completion helpers `ipcomp_post_acomp`, `ipcomp_input_done2`, `ipcomp_output_done2`; exported datapath `ipcomp_input`, `ipcomp_output`, lifecycle `ipcomp_init_state`, `ipcomp_destroy`.
- Dependencies: uses crypto acomp API, `xfrm_state`, algorithm lookup via `xfrm_calg_get_byname`, and async resume into `xfrm_input_resume` / `xfrm_output_resume`.
- Integration role: plugs into transform-specific `x->type` handlers for the IPComp protocol and manages scratch output pages/frags around compression and decompression.
- Risks: async completion and SKB fragment rebuilding are delicate; decompressed data is appended as frags and truesize is adjusted; IPComp is rejected with encapsulation and requires a valid compression algorithm.
- Study notes: threshold behavior comes from algorithm descriptors, not from this file; follow `ipcomp_setup_req` to see how linearization/COW choices affect scatterlist shape.

## `sources/bpf-next/net/xfrm/xfrm_iptfs.c`
- Purpose: implements IP-TFS/AGGFRAG tunnel mode for XFRM, including ingress aggregation/fragmentation, egress reorder/reassembly, timers, state cloning, and user-configurable SA parameters.
- Important symbols: `struct xfrm_iptfs_data` and `xfrm_iptfs_config`; alloc/frag-sharing helpers (`iptfs_alloc_skb`, frag-walk helpers); receive path `iptfs_input`, `iptfs_input_ordered`, `iptfs_reassem_cont`, reorder helpers and `iptfs_drop_timer`; send path `iptfs_output_collect`, `iptfs_output_queued`, `iptfs_first_skb`, `iptfs_copy_create_frags`, `iptfs_delay_timer`; state ops via `iptfs_mode_cbs`.
- Dependencies: depends on ESP/XFRM mode callbacks, hrtimers, GRO, tracepoints from `trace_iptfs.h`, skb sequencing helpers, and crypto AEAD block/authsize data for MTU calculation.
- Integration role: registers as `XFRM_MODE_IPTFS`, overriding output collection and input processing beyond standard tunnel mode; it modifies `x->props.header_len`/`enc_hdr_len` and carries SA-specific queue/reorder state in `x->mode_data`.
- Risks: highest-complexity file in this subset. It mixes timers, queue accounting, reorder windows, fragment sharing versus copying, partial reassembly state, and recursive reinjection through `xfrm_input(..., -2)`. Mismanaging sequence ordering or SKB ownership would be catastrophic.
- Study notes: separate mental models help: outbound side is “queue, maybe fragment, aggregate, timer flush”; inbound side is “reorder by ESP seq, reconstruct inner packets, reinject”. The tracepoints are essential for understanding behavior.

## `sources/bpf-next/net/xfrm/xfrm_nat_keepalive.c`
- Purpose: sends periodic UDP NAT-T keepalive packets (`0xFF`) for XFRM states with configured keepalive intervals.
- Important symbols: `struct nat_keepalive`; per-CPU raw UDP control sockets; `nat_keepalive_send_ipv4` / `nat_keepalive_send_ipv6`; delayed work `nat_keepalive_work`; per-state evaluator `nat_keepalive_work_single`; exported lifecycle `xfrm_nat_keepalive_init`, `xfrm_nat_keepalive_fini`, `xfrm_nat_keepalive_state_updated`.
- Dependencies: uses IPv4/IPv6 routing/xmit helpers, per-net delayed work, `xfrm_state_walk`, and state fields `nat_keepalive_interval`, `nat_keepalive_expiration`, `lastused`.
- Integration role: background maintenance facility tied into the broader XFRM net namespace state store; when a state is updated, work is scheduled to decide next send time.
- Risks: time calculations use `time64_t` seconds plus per-state locking, so stale `lastused` or interval handling directly affects wire traffic; per-CPU sockets temporarily swap their associated net namespace with `sock_net_set`, which is subtle.
- Study notes: this is not a general keepalive transport layer; it is narrowly for NAT-T ESP states and only emits the single-byte payload expected by NAT keepalive peers.

## `sources/bpf-next/net/xfrm/xfrm_output.c`
- Purpose: core outbound XFRM encapsulation pipeline, covering transport/tunnel/BEET/IPTFS header preparation, replay/lifetime updates, software and hardware-offload paths, GSO handling, and PMTU/error signaling.
- Important symbols: space prep `xfrm_skb_check_space`; mode-specific builders `xfrm4_transport_output`, `xfrm6_transport_output`, `xfrm4_tunnel_encap_add`, `xfrm6_tunnel_encap_add`, BEET helpers, `xfrm_outer_mode_output`; state machine `xfrm_output_one`, `xfrm_output_resume`, `xfrm_output`; PMTU helpers `xfrm4_tunnel_check_size`, `xfrm6_tunnel_check_size`, `xfrm_local_error`.
- Dependencies: depends on `xfrm_inout.h`, transform type callbacks `x->type->output`, mode callbacks `x->mode_cbs->prepare_output`, offload helpers in `xfrm_device.c`, netfilter hooks, and dst stacking.
- Integration role: this is the main egress engine. It prepares outer headers, updates state/replay counters, invokes transform-specific encryption/authentication, then unwinds one dst/xfrm layer at a time until normal routing/output resumes.
- Risks: control flow spans software crypto, async `-EINPROGRESS`, direct packet offload, GSO segmentation, and nested XFRM dst chains. Header pointer movement is mode/family specific and easy to misunderstand.
- Study notes: pair `xfrm_output` with `xfrm_output_one` for the full story. `xfrm_output` decides offload/GSO/checksum strategy; `xfrm_output_one` performs per-SA encapsulation and dst popping.
