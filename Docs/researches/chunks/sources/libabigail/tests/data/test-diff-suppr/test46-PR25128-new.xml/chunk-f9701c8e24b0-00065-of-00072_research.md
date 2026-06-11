## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

**Purpose:** Partial ABIXML fixture for libabigail diff/suppression testing, apparently the “new” side of `test46-PR25128`. This chunk records 64-bit C ABI metadata for Android/Linux kernel networking translation units: struct/union layouts, pointer/function types, global functions, and globals.

**Important ABI content:**
- IPv4 diagnostics/XFRM: `inet_diag_msg_common_fill`, `inet_sk_diag_fill`, `inet_diag_register`, `xfrm4_rcv`, `xfrm4_protocol_register`.
- XFRM core: policy/state/input/output/replay/algo/ipcomp symbols such as `xfrm_policy_alloc`, `xfrm_policy_insert`, `xfrm_lookup`, `xfrm_state_alloc`, `xfrm_state_lookup`, `xfrm_input`, `xfrm_output`, `xfrm_init_replay`, `xfrm_aead_get_byname`, `ipcomp_input`.
- UNIX sockets: globals `unix_socket_table`, `unix_table_lock`, `gc_inflight_list`, `unix_gc_lock`, and helpers like `unix_peer_get`, `unix_attach_fds`.
- IPv6 stack: `inet6_bind`, `ip6_xmit`, `ip6_dst_lookup_flow`, `ip6_input`, `ipv6_chk_addr`, route/FIB functions, socket option handlers, NDISC, UDP/raw/ICMP/mcast/datagram/flowlabel helpers, XFRM6 protocol/input/output, netfilter, ESP6.
- ABI-sensitive layout records include `inet_diag_sockid`, `inet_diag_req_v2`, `inet_diag_handler`, `xfrm_policy_afinfo`, `xfrm_dst`, `xfrm_mgr`, `xfrm_state_afinfo`, `sec_path`, `xfrm_algo_desc`, `ipv6hdr`, `ipcm6_cookie`, `xfrm6_protocol`.

**Dependencies:** The XML references Linux kernel headers and implementation paths under `/ws/android/kernel/aosp/common-mainline/common/...`, especially `include/net/xfrm.h`, `include/net/ipv6.h`, UAPI headers, socket/skbuff/net/device types, routing types, and kernel callback/function-pointer contracts.

**Integration role:** This is test data, not executable code. Libabigail uses these declarations to compare ABI graphs and suppression behavior. The `<abi-instr>` blocks group declarations by original compilation unit, while `type-id-*` references connect structs, pointers, qualified types, arrays, and function signatures across the ABI corpus.

**Risks:** The chunk is only a partial view, so many referenced `type-id-*` definitions are outside the prompt. Small edits to symbol names, type IDs, layout offsets, bit sizes, or filepath/line metadata could change expected test behavior. Anonymous structs/unions and bitfield-like offsets are especially fragile in ABI comparisons.

**Study notes:** Read this as a serialized ABI graph. Focus on exported `function-decl`/`var-decl` entries, struct sizes, member offsets, and callback function types. Do not infer implementation behavior from these entries; function bodies and many type definitions are not visible here.
