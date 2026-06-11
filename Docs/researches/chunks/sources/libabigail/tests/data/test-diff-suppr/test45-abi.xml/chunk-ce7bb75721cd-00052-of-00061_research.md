## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is ABI XML test data, not executable source. It records a 64-bit C89 ABI surface for multiple Linux networking translation units, using `<abi-instr>` blocks with exported variables, function declarations, struct/union/enum layouts, typedefs, pointer types, and function-pointer signatures. It is likely consumed by libabigail ABI-diff/suppression tests to validate symbol/type comparison behavior.

Important visible areas:

- Traffic control scheduler/classifier ABI: `net/sched/sch_api.c`, `cls_api.c`, `act_api.c`, `sch_fifo.c`, `ematch.c`.
  Key symbols include qdisc registration/hash/watchdog/class helpers, `tcf_block_*`, `tcf_exts_*`, `tc_setup_cb_*`, `tc_setup_flow_action`, action registry/IDR helpers, FIFO qdisc ops, and ematch tree validation/matching/dumping.
- Netlink/generic netlink ABI: `net/netlink/af_netlink.c`, `genetlink.c`.
  Exposes `netlink_table`, `netlink_kernel_cfg`, `netlink_dump_control`, `genl_family`, `genl_ops`, `genl_info`, plus APIs such as `netlink_unicast`, `netlink_broadcast*`, `__netlink_kernel_create`, `netlink_ack`, `genl_register_family`, `genlmsg_put`, and multicast/notify helpers.
- Netfilter/conntrack ABI: `net/netfilter/core.c`, `nf_log.c`, `nf_queue.c`, `nf_sockopt.c`, `utils.c`, `nfnetlink.c`, `nf_conntrack_*`.
  Captures hook registration, queueing, logging, sockopt dispatch, checksum/route helpers, nfnetlink subsystem dispatch, conntrack allocation/lookup/confirm/destroy, expectations, helpers, protocol hooks, extensions, sequence adjustment, event cache, GRE keymaps, and NAT helper hook variables for Amanda/FTP.

Important ABI symbols/configuration include exported globals such as `nl_table`, `nl_table_lock`, `nf_ipv6_ops`, `nf_ct_hook`, `nf_nat_hook`, `nfnl_ct_hook`, `nf_conntrack_hash`, `nf_conntrack_locks`, `nf_conntrack_max`, `nf_ct_expect_hash`, `nf_ct_helper_hash`, `pfifo_qdisc_ops`, and `bfifo_qdisc_ops`. Struct layout details are central: sizes and member offsets are recorded for types like `tc_action`, `tc_action_ops`, `tcf_exts`, `netlink_table`, `genl_family`, `nf_hook_ops`, `nf_loginfo`, `nf_queue_entry`, `nfnetlink_subsystem`, `nf_conntrack_l4proto`, and `nf_ct_ext_type`.

Dependencies are encoded through `type-id-*` references, many pointing outside this chunk. Visible dependencies include kernel networking headers under `include/net/*`, `include/linux/netfilter*`, `include/linux/netlink.h`, and UAPI headers such as `include/uapi/linux/pkt_cls.h`, `genetlink.h`, and conntrack headers. Function-pointer fields are especially dependency-heavy because they tie structs to callback ABIs.

Integration role: this file gives libabigail a fixed ABI corpus for comparison. The important behavior is not runtime execution but stable parsing, type graph reconstruction, symbol matching via `elf-symbol-id`, and detecting or suppressing ABI changes across large kernel-style APIs.

Risks/study notes:

- Do not treat `type-id-*` names as stable semantic identifiers outside this XML; they are local cross-reference handles.
- ABI meaning comes from sizes, offsets, const qualification, pointer indirection, function signatures, visibility, binding, filepath/line metadata, and `elf-symbol-id`.
- This is a partial chunk: several referenced types are defined earlier/later and the final `nf_conntrack_h323_main.c` block is cut mid-structure, so conclusions about those types must stay local to visible declarations.
- For ABI-diff tests, small edits to struct member order, enum values, function parameter types, return types, symbol visibility, or exported global types can materially change expected behavior.
