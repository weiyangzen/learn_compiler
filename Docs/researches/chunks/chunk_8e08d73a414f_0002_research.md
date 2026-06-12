# Chunk Research: chunk_8e08d73a414f_0002

Source path: `sources/linux/net/core/filter.c`  
Line range: 9867-12622

## Scope and Boundary Notes

This chunk starts in the middle of `bpf_convert_ctx_access()` at the `struct __sk_buff` `pkt_type` case and continues through many BPF program-type context conversion tables, socket filter detach/readback helpers, reuseport and socket-lookup program support, BTF socket cast helpers, dynptr/kfunc helpers, and kfunc registration. It ends at `late_initcall(init_subsystem)`, which registers the tracing socket-iterator kfunc set.

Several functions and helpers used here are defined outside this chunk, including verifier access validators, helper-prototype selectors, skb byte-load primitives, timestamp conversion helpers, `bpf_convert_shinfo_access()`, filter attach paths, and the BTF socket type list macro definitions.

## APIs and Exports Covered

Public or externally linked symbols in this chunk include:

- `bpf_sock_convert_ctx_access()`: lowers `struct bpf_sock` virtual context fields to real `struct sock` / `struct sock_common` loads and selected writes.
- `sk_filter_verifier_ops`, `sk_filter_prog_ops`, `tc_cls_act_verifier_ops`, `tc_cls_act_prog_ops`, `xdp_verifier_ops`, `xdp_prog_ops`, `cg_skb_*`, `lwt_*`, `cg_sock_*`, `cg_sock_addr_*`, `sock_ops_*`, `sk_skb_*`, `sk_msg_*`, and `flow_dissector_*`: program-type verifier/prog operation tables.
- `sk_detach_filter()`: exported with `EXPORT_SYMBOL_GPL`, detaches and uncharges an attached socket filter.
- `sk_get_filter()`: copies the original classic BPF program for `SO_GET_FILTER`-style users.
- Under `CONFIG_INET`, `bpf_run_sk_reuseport()`, reuseport helper prototypes, `sk_reuseport_verifier_ops`, `sk_reuseport_prog_ops`, `sk_lookup_verifier_ops`, and `sk_lookup_prog_ops`.
- `bpf_prog_change_xdp()`: updates the XDP BPF dispatcher.
- BTF socket conversion helpers and prototypes: `bpf_skc_to_tcp6_sock`, `bpf_skc_to_tcp_sock`, `bpf_skc_to_tcp_timewait_sock`, `bpf_skc_to_tcp_request_sock`, `bpf_skc_to_udp6_sock`, `bpf_skc_to_unix_sock`, `bpf_skc_to_mptcp_sock`, and `bpf_sock_from_file`.
- Metadata and dynptr helpers: `bpf_skb_meta_pointer()`, `__bpf_skb_meta_store_bytes()`, `bpf_dynptr_from_skb()`, `bpf_dynptr_from_skb_meta()`, `bpf_dynptr_from_xdp()`, and `bpf_dynptr_from_skb_rdonly()`.
- kfuncs: `bpf_sock_addr_set_sun_path()`, `bpf_sk_assign_tcp_reqsk()`, `bpf_sock_ops_enable_tx_tstamp()`, `bpf_xdp_pull_data()`, and `bpf_sock_destroy()`.
- Init hooks: `bpf_kfunc_init()` and `init_subsystem()`, both registered with `late_initcall()`.

Static conversion functions in this chunk include `tc_cls_act_convert_ctx_access()`, `xdp_convert_ctx_access()`, `sock_addr_convert_ctx_access()`, `sock_ops_convert_ctx_access()`, `bpf_convert_data_end_access()`, `sk_skb_convert_ctx_access()`, `sk_msg_convert_ctx_access()`, `sk_reuseport_convert_ctx_access()`, and `sk_lookup_convert_ctx_access()`.

## Context Access Conversion Flow

The beginning of the chunk continues `bpf_convert_ctx_access()` for `struct __sk_buff`. It maps virtual skb context fields to concrete kernel object fields by emitting replacement BPF instructions into `insn_buf`:

- `pkt_type` loads the packed skb packet type byte, masks `PKT_TYPE_MAX`, and shifts on big-endian bitfield layouts.
- `queue_mapping` supports reads and bounded writes to `skb->queue_mapping`. Stores at or above `NO_QUEUE_MAPPING` are suppressed or guarded.
- VLAN, skb control buffer, `tc_classid`, `data`, `data_meta`, `data_end`, `tc_index`, `napi_id`, socket family/address/port fields, timestamps, GSO fields, `wire_len`, `sk`, and hardware timestamp fields are translated to loads/stores against `struct sk_buff`, `qdisc_skb_cb`, `bpf_skb_data_end`, `sock_common`, or `skb_shared_info`.
- `prog->cb_access` is set when the BPF program accesses `__sk_buff->cb[]`, telling later verifier/JIT paths that skb control-buffer state is used.
- Compile-time `BUILD_BUG_ON()` assertions protect ABI expectations for field sizes and offsets.

`bpf_sock_convert_ctx_access()` lowers `struct bpf_sock` fields. It allows writes to `bound_dev_if`, `mark`, and `priority`, and read-only loads for family, type, protocol, IPv4/IPv6 addresses, ports, state, and `rx_queue_mapping`. IPv6-disabled builds synthesize zero for IPv6 fields. Missing socket RX queue mapping support returns `-1`.

`tc_cls_act_convert_ctx_access()` specializes `__sk_buff->ifindex` by loading `skb->dev->ifindex`, then delegates all other fields back to `bpf_convert_ctx_access()`.

`xdp_convert_ctx_access()` translates `struct xdp_md` fields to `struct xdp_buff` fields: `data`, `data_meta`, `data_end`, RX device ifindex, RX queue index, and egress device ifindex through `xdp_buff->rxq` or `txq`.

`sock_addr_convert_ctx_access()` uses local macros to load or store nested fields reachable through `struct bpf_sock_addr_kern`:

- User address fields are accessed through `uaddr` as `sockaddr`, `sockaddr_in`, or `sockaddr_in6`.
- `user_port` relies on compile-time equality of IPv4 and IPv6 port offsets and narrows to the actual load/store byte width.
- Kernel socket fields are read through `sk`.
- Message source address fields treat `t_ctx` as `struct in_addr` or `struct in6_addr`.
- Stores preserve a temporary register by saving it into a temporary context field before loading the nested pointer.

`sock_ops_convert_ctx_access()` is the largest conversion routine in this chunk. It maps `struct bpf_sock_ops` fields to `struct bpf_sock_ops_kern`, `struct sock`, `struct sock_common`, `struct tcp_sock`, and optional skb state:

- `replylong[]` supports read/write through the kernel context.
- Connection identity fields load from `sk`.
- TCP state/stat fields use macros that first check `is_locked_tcp_sock`; unavailable or unlocked contexts return zero for reads.
- Writes to fields such as `sk_txhash` are gated by the same locked TCP/full socket checks and preserve scratch registers through `bpf_sock_ops_kern.temp`.
- Optional skb fields load `skb`, check for NULL, and then load skb data, len, TCP flags, or shared-info hardware timestamps.

`bpf_convert_data_end_access()` computes `skb->data + skb_headlen()` as `skb->data + skb->len - skb->data_len`, using `BPF_REG_AX` and saving a temporary register in `sk_skb_cb.temp_reg` when source and destination registers alias.

`sk_skb_convert_ctx_access()` overrides `__sk_buff->data_end` and `cb[]` handling for SK_SKB programs, using `sk_skb_cb` layout and setting `prog->cb_access`, then delegates remaining fields.

`sk_msg_convert_ctx_access()` translates `struct sk_msg_md` fields to `struct sk_msg`, `struct sk_msg_sg`, and socket fields. It asserts `struct sk_msg.sg` starts at offset zero, so `size` can be loaded from `struct sk_msg_sg` using the same base pointer.

## Program Operation Tables

The verifier/prog ops tables bind each BPF program type to its helper-prototype resolver, context access validator, context conversion routine, prologue generator, test-run hook, load-absolute generator, or BTF struct access hook. Most tables combine validators and helpers defined earlier in the file with conversion routines defined in this chunk.

Examples:

- Socket filters use `sk_filter_func_proto`, `sk_filter_is_valid_access`, `bpf_convert_ctx_access`, `bpf_gen_ld_abs`, and `bpf_prog_test_run_skb`.
- TC cls/act programs use TC-specific validator/prologue/BTF access and `bpf_prog_test_run_skb`.
- XDP programs use XDP-specific helpers/access/conversion, a noop prologue, XDP BTF access, and `bpf_prog_test_run_xdp`.
- CGROUP_SOCK, CGROUP_SOCK_ADDR, SOCK_OPS, SK_SKB, SK_MSG, FLOW_DISSECTOR, and LWT variants each connect their program type to the relevant conversion and helper policy.

These tables are the primary integration surface between BPF program type registration and verifier/JIT context rewriting.

## Socket Filter Detach and Readback

`sk_detach_filter()` requires that `SOCK_FILTER_LOCKED` is not set, dereferences `sk->sk_filter` under the socket lock, clears the RCU pointer, uncharges the filter with `sk_filter_uncharge()`, and returns `0` or `-ENOENT`.

`sk_get_filter()` locks the socket option path, retrieves the attached filter, and copies only the original classic BPF program (`filter->prog->orig_prog`) back to userspace. It returns:

- `0` when no filter is attached.
- `-EACCES` when the attached eBPF program has no original classic program.
- the filter instruction count when `len == 0`.
- `-EINVAL` when the supplied length is too small.
- `-EFAULT` on failed copy.

The API returns the number of filter blocks rather than bytes.

## Reuseport Program Support

Under `CONFIG_INET`, `bpf_init_reuseport_kern()` constructs `struct sk_reuseport_kern` from reuseport group state, skb, selected socket candidate, migrating socket, packet data end, hash, reuseport id, and `bind_inany`.

`bpf_run_sk_reuseport()` runs a reuseport BPF program against that kernel context and returns `reuse_kern.selected_sk` on `SK_PASS`; otherwise it returns `ERR_PTR(-ECONNREFUSED)`.

The `sk_select_reuseport` helper:

- Looks up a socket in a reuseport sockarray or other map.
- Validates that the candidate still has reuseport state.
- Rejects sockets from a different reuseport group, protocol, family, or bound address class with targeted errors.
- Stores the selected socket in `reuse_kern->selected_sk`.
- Drops refcounted sockets on error, because lookups from generic socket maps may return referenced TCP established sockets.

Reuseport program helper dispatch allows `sk_select_reuseport`, skb byte loading, relative byte loading, socket cookies, coarse time, and base helpers.

`sk_reuseport_is_valid_access()` permits read-only access to packet pointers, hash, `sk`, `migrating_sk`, and narrowable fields such as Ethernet protocol, IP protocol, `bind_inany`, and length. It annotates packet and socket pointer register types for the verifier. `sk_reuseport_convert_ctx_access()` then lowers those fields to loads from `sk_reuseport_kern`, nested `skb`, or nested `sk`.

## Socket Lookup Program Support

`bpf_sk_lookup_enabled` is a static key exported to other networking code. `bpf_sk_lookup_assign()` is the main socket-lookup selection helper:

- Validates flags (`REPLACE`, `NO_REUSEPORT`).
- Rejects refcounted sockets, non-listening TCP sockets, and UDP sockets not in `TCP_CLOSE`.
- Checks protocol and family compatibility with the lookup context.
- Rejects replacing an existing selected socket unless `BPF_SK_LOOKUP_F_REPLACE` is present.
- Stores `ctx->selected_sk` and `ctx->no_reuseport`.

`sk_lookup_func_proto()` exposes perf event output, `sk_assign`, `sk_release`, and common socket helpers via `bpf_sk_base_func_proto()`.

`sk_lookup_is_valid_access()` is read-only and supports the selected socket pointer, family/protocol, IPv4/IPv6 addresses, ports, and ingress ifindex. It preserves backward compatibility by allowing 4-byte reads of the 2-byte remote port and reads of zero padding after `remote_port`.

`sk_lookup_convert_ctx_access()` maps public `struct bpf_sk_lookup` fields into `struct bpf_sk_lookup_kern`. IPv6 source/destination pointers may be NULL, so generated code loads the pointer, skips the actual word load if NULL, and otherwise reads the selected IPv6 word. The second half of the compatibility remote-port access returns a synthetic zero halfword.

## BTF Socket Cast Helpers

The BTF ID list `btf_sock_ids` supplies type IDs for socket-family casts. The helpers convert `struct sock` / `sock_common` pointers to more specific BTF-typed socket pointers when runtime protocol, family, type, state, or protocol implementation matches:

- TCP IPv6 full socket: requires fullsock, TCP, stream, AF_INET6.
- TCP full socket: requires fullsock and `sk_is_tcp()`.
- TCP timewait and request sockets: match `tcp_prot` or `tcpv6_prot` plus state.
- UDP IPv6 full socket: requires UDP datagram AF_INET6.
- UNIX socket: uses `sk_is_unix()`.
- MPTCP socket: returns `bpf_mptcp_sock_from_subflow(sk)`.
- `bpf_sock_from_file()` maps `struct file *` to `struct socket *` through `sock_from_file()`.

`bpf_sk_base_func_proto()` exposes these helpers, plus coarse time, to socket-related program types. Most socket cast helpers are hidden unless `bpf_token_capable(prog->aux->token, CAP_PERFMON)` succeeds. The MPTCP helper uses `ARG_PTR_TO_SOCK_COMMON`, whereas most casts take `ARG_PTR_TO_BTF_ID_SOCK_COMMON`.

## Dynptr, Metadata, and kfunc Helpers

`bpf_skb_meta_pointer()` computes a pointer into skb metadata as `skb_metadata_end(skb) - skb_metadata_len(skb) + offset`.

`__bpf_skb_meta_store_bytes()` rejects nonzero flags, ensures skb writability with `bpf_try_make_writable(skb, 0)`, and copies into metadata with `memmove()`.

`bpf_dynptr_from_skb()`, `bpf_dynptr_from_skb_meta()`, and `bpf_dynptr_from_xdp()` initialize dynptrs for skb packet data, skb metadata, and XDP buffers respectively. All reject nonzero flags, set the dynptr null on invalid flags, and otherwise call `bpf_dynptr_init()` with the correct dynptr type and length. `bpf_dynptr_from_skb_rdonly()` wraps the skb dynptr initializer and marks the dynptr read-only.

`bpf_sock_addr_set_sun_path()` allows a CGROUP_SOCK_ADDR kfunc to replace a UNIX socket path. It requires AF_UNIX, rejects unnamed or too-large paths, copies `sun_path`, and updates `uaddrlen`.

`bpf_sk_assign_tcp_reqsk()` creates and attaches a synthetic TCP request socket from BPF-provided request attributes for SYN-cookie handling. When `CONFIG_SYN_COOKIES` is enabled it validates:

- attribute size and reserved fields,
- TC ingress context,
- network namespace match,
- IPv4/IPv6 packet protocol and minimum MSS,
- listening TCP non-MPTCP socket,
- sysctl support and bounds for window scaling, SACK, and timestamps.

It allocates a request sock, populates request, inet request, and TCP request fields, orphans the skb, assigns `skb->sk` to the request socket, and sets `sock_pfree` destructor. Without SYN cookies it returns `-EOPNOTSUPP`.

`bpf_sock_ops_enable_tx_tstamp()` only works during `BPF_SOCK_OPS_TSTAMP_SENDMSG_CB`, rejects flags, and marks the skb shared-info/TCP control block for BPF TX timestamp acknowledgment tracking.

`bpf_xdp_pull_data()` makes at least `len` bytes directly accessible in the linear XDP data area for non-linear XDP buffers. It returns early if the current linear data is sufficient, rejects invalid lengths or insufficient combined headroom/tailroom, may shift metadata/data downward, copies bytes from fragments into the linear area, shrinks consumed fragments, compacts the fragment array, and clears XDP fragment flags once all fragments are consumed.

`bpf_sock_destroy()` is registered for tracing socket iteration contexts. It requires a protocol destroy handler and TCP/UDP protocol, then calls `sk->sk_prot->diag_destroy(sk, ECONNABORTED)`.

## Registration Flow

`bpf_kfunc_init()` registers BTF kfunc sets for multiple BPF program types:

- skb dynptr kfuncs for SCHED_CLS, SCHED_ACT, SK_SKB, SOCKET_FILTER, CGROUP_SKB, LWT variants, NETFILTER, and TRACING.
- skb metadata dynptr kfuncs for SCHED_CLS and SCHED_ACT.
- XDP dynptr and pull-data kfuncs for XDP.
- UNIX path-setting kfunc for CGROUP_SOCK_ADDR.
- TCP request-socket assignment kfunc for SCHED_CLS.
- sock_ops TX timestamp kfunc for SOCK_OPS.

The function chains registrations with `ret = ret ?: ...`, stopping at the first failure. It is invoked with `late_initcall()`.

`init_subsystem()` registers the socket destroy kfunc set for tracing programs. `tracing_iter_filter()` restricts `bpf_sock_destroy()` to programs whose expected attach type is `BPF_TRACE_ITER`; other tracing programs receive `-EACCES`.

## State and Side Effects

State mutated in this chunk includes:

- Generated BPF instruction streams in `insn_buf`.
- `*target_size`, which communicates concrete field width after context lowering.
- `prog->cb_access` when BPF code touches skb control buffers.
- Socket filter state: `sk->sk_filter` is cleared by `sk_detach_filter()`.
- Reuseport selection state: `reuse_kern->selected_sk`.
- Socket lookup selection state: `ctx->selected_sk` and `ctx->no_reuseport`.
- skb metadata contents via `__bpf_skb_meta_store_bytes()`.
- dynptr kernel state through `bpf_dynptr_init()`, `bpf_dynptr_set_null()`, and `bpf_dynptr_set_rdonly()`.
- socket address storage and length for AF_UNIX sock_addr contexts.
- skb ownership and destructor fields in `bpf_sk_assign_tcp_reqsk()`.
- skb shared-info and TCP skb control block timestamp flags in `bpf_sock_ops_enable_tx_tstamp()`.
- XDP buffer data pointers, metadata pointers, fragment counts, fragment sizes, and fragment flags in `bpf_xdp_pull_data()`.
- BPF dispatcher state in `bpf_prog_change_xdp()`.
- Global kfunc registration tables during late init.

## Dependencies

This chunk depends heavily on:

- BPF verifier/JIT infrastructure: `struct bpf_insn`, `BPF_LDX_MEM`, `BPF_EMIT_STORE`, `BPF_RAW_INSN`, verifier ops, prog ops, register types, function prototypes, BTF kfunc registration, and dispatchers.
- Networking core structures: `sk_buff`, `skb_shared_info`, `skb_shared_hwtstamps`, `net_device`, `sock`, `sock_common`, `tcp_sock`, `tcp_skb_cb`, `sk_msg`, `xdp_buff`, `xdp_rxq_info`, `xdp_txq_info`, `sock_reuseport`, and `request_sock` variants.
- Kernel config gates: `CONFIG_NET_SCHED`, `CONFIG_NET_RX_BUSY_POLL`, `CONFIG_IPV6`, `CONFIG_INET`, and `CONFIG_SYN_COOKIES`.
- Socket protocol globals and helpers such as `tcp_prot`, `tcpv6_prot`, `sk_is_tcp()`, `sk_is_udp()`, `sk_fullsock()`, `sk_is_refcounted()`, `ipv6_only_sock()`, `sock_from_file()`, `bpf_mptcp_sock_from_subflow()`, and protocol `diag_destroy`.
- skb/XDP data helpers such as `skb_headlen()`, `skb_metadata_len()`, `skb_metadata_end()`, `bpf_try_make_writable()`, `xdp_get_buff_len()`, `xdp_get_shared_info_from_buff()`, `xdp_data_hard_end()`, `xdp_data_meta_unsupported()`, `bpf_xdp_shrink_data()`, and XDP fragment flag helpers.
- TCP/SYN-cookie helpers and state: `inet_reqsk_alloc()`, `inet_rsk()`, `tcp_rsk()`, TCP sysctls, TCP timestamp clock conversion, and request socket ops.

## Risks and Edge Cases

- Context conversion correctness depends on precise field sizes and offsets; many cases are protected by `BUILD_BUG_ON()`, but unguarded nested offset assumptions still require corresponding verifier access checks outside this chunk.
- Several conversion routines use scratch registers (`BPF_REG_9`, decremented alternatives, and `BPF_REG_AX`) and temporary context fields. Register aliasing is handled locally, but mistakes can corrupt program-visible register values.
- The chunk begins mid-`bpf_convert_ctx_access()`, so validation rules for these `__sk_buff` fields are not visible here. Safety relies on earlier `*_is_valid_access()` logic.
- For socket-derived context fields, emitted instructions often dereference `skb->sk`, `bpf_sock_ops_kern.sk`, or nested socket state without local NULL checks. The program-type context creation and verifier policy must guarantee validity.
- Reuseport selection must handle map lookups from different map types. The error path drops refcounted sockets, but non-refcounted RCU sockets are left alone; this depends on map lookup lifetime semantics outside this chunk.
- `bpf_sk_lookup_assign()` rejects refcounted sockets and non-listening TCP sockets. Any mismatch between helper type annotations and runtime socket lifetime can produce unsafe selected socket references.
- `bpf_skc_to_*` helpers expose typed BTF pointers only after runtime checks. Their availability is also capability-gated; callers must handle NULL helper prototypes when lacking `CAP_PERFMON`.
- `bpf_sk_assign_tcp_reqsk()` mutates skb ownership and installs a request socket. The function has many protocol, namespace, and sysctl preconditions; missing validation would risk malformed half-open TCP state.
- `bpf_xdp_pull_data()` shifts metadata and packet pointers and consumes fragments. Any direct packet pointers checked before this kfunc become invalid, which the verifier must model through kfunc side-effect metadata not shown in this chunk.
- `bpf_sock_destroy()` calls protocol destroy handlers synchronously and assumes the BPF context has acquired socket locks. The chunk enforces attach type but not the actual lock acquisition mechanism; that contract is external.
- `bpf_kfunc_init()` uses first-error-wins registration. A failure registering one set prevents later sets from registering and can disable kfuncs for unrelated program types.

## Unresolved Cross-Chunk References

- The start of `bpf_convert_ctx_access()` and its preceding cases are outside this chunk; the local report only covers the tail of its `switch`.
- Access validators such as `sk_filter_is_valid_access`, `tc_cls_act_is_valid_access`, `xdp_is_valid_access`, `sock_filter_is_valid_access`, `sock_addr_is_valid_access`, `sock_ops_is_valid_access`, `sk_skb_is_valid_access`, `sk_msg_is_valid_access`, `flow_dissector_is_valid_access`, and `lwt_is_valid_access` are referenced but not defined here.
- Helper prototype selectors such as `sk_filter_func_proto`, `tc_cls_act_func_proto`, `xdp_func_proto`, `cg_skb_func_proto`, `sock_filter_func_proto`, `sock_addr_func_proto`, `sock_ops_func_proto`, `sk_skb_func_proto`, `sk_msg_func_proto`, and `flow_dissector_func_proto` are referenced but mostly defined earlier.
- Low-level byte-load helpers (`____bpf_skb_load_bytes`, `____bpf_skb_load_bytes_relative`) and generic helpers (`bpf_base_func_proto`, `bpf_sk_release_proto`, `bpf_event_output_data_proto`) are external to this chunk.
- Timestamp and shared-info conversion helpers (`bpf_convert_tstamp_write`, `bpf_convert_tstamp_read`, `bpf_convert_tstamp_type_read`, `bpf_convert_shinfo_access`) are used but defined elsewhere.
- Filter attach/charge paths are outside this chunk; this chunk only covers detach and readback.
- BTF socket type macro expansion (`BTF_SOCK_TYPE_xxx`) and enum/index mapping are not visible here but are required for the `btf_sock_ids` layout.
- Verifier metadata for kfunc side effects, especially pointer invalidation after `bpf_xdp_pull_data()` and locking requirements for `bpf_sock_destroy()`, is not shown here.
