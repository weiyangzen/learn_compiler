## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is an ABI XML fixture, not executable code. It records 64-bit C89 ABI information for Android kernel networking translation units, with source paths, type IDs, struct layouts, function signatures, exported variable declarations, ELF symbol IDs, and member offsets. Its integration role is to give libabigail test input for ABI diff/suppression behavior against a “new” XML corpus.

Important configuration visible here: every listed `abi-instr` uses `version='1.0'`, `address-size='64'`, and `language='LANG_C89'`. Type identity is represented through `type-id-*` references, so function and member meaning depends on declarations elsewhere in the XML as well as declarations visible in this chunk.

Major ABI areas covered:

- `net/sched`: qdisc/classifier/action ABI, including `register_tcf_proto_ops`, `tcf_block_get_ext`, `tcf_classify`, `tc_setup_flow_action`, `tcf_register_action`, `tcf_action_exec`, FIFO qdisc globals `pfifo_qdisc_ops` / `bfifo_qdisc_ops`, and ematch registration/tree APIs.
- `net/netlink`: core netlink ABI from `af_netlink.c`, including `netlink_unicast`, `netlink_broadcast(_filtered)`, `__netlink_kernel_create`, `netlink_ack`, `netlink_rcv_skb`, notifier registration, and global state such as `nl_table` / `nl_table_lock`.
- `net/netlink/genetlink.c`: generic netlink family ABI, including `genl_family`, `genl_ops`, `genl_info`, `genl_register_family`, `genl_unregister_family`, `genlmsg_put`, multicast, and notify APIs.
- `net/netfilter`: hook, queue, logging, sockopt, checksum/routing, nfnetlink, conntrack, expectation, and helper ABI. Visible exports include `nf_register_net_hook`, `nf_hook_slow`, `nf_ct_attach`, `nf_log_packet`, `nf_queue`, `nf_reinject`, `nf_setsockopt`, `nf_checksum`, `nfnetlink_send`, many `nf_conntrack_*` functions, and expectation APIs such as `nf_ct_expect_alloc`.

Important symbols/types include large callback-heavy structs whose layout is ABI-sensitive: `tc_action`, `tc_action_ops`, `tcf_exts`, `tcf_ematch_ops`, `netlink_table`, `netlink_kernel_cfg`, `genl_family`, `nf_hook_ops`, `nf_ct_hook`, `nf_nat_hook`, `nfnetlink_subsystem`, `nfnl_callback`, `nf_conntrack_l4proto`, and `nf_conntrack_expect_policy`. Several global variables are also ABI-relevant, including `nf_ipv6_ops`, `nf_ct_hook`, `nf_nat_hook`, `nf_conntrack_hash`, `nf_conntrack_htable_size`, `nf_conntrack_max`, and `nf_ct_expect_hash`.

Dependencies are expressed structurally through XML `type-id` links rather than includes. Many signatures depend on kernel networking types such as `sk_buff`, `net`, `sock`, `net_device`, netlink attributes, conntrack tuples/zones, qdisc/classifier objects, and callback function pointer types. Because this is a partial chunk, some referenced type IDs are not defined in the visible text.

Risks for ABI testing: member offset or size changes in the listed structs, enum value changes such as `tca_id` or `ip_conntrack_info`, callback signature changes, exported symbol additions/removals, and const/pointer qualification changes would all be material to libabigail comparisons. Study this as generated ABI evidence: prefer following `elf-symbol-id`, `type-id`, `size-in-bits`, and `layout-offset-in-bits` over source-level assumptions.
