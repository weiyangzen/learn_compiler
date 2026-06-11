## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is a partial `libabigail` ABI XML corpus. It records debug-info-derived ABI declarations, mostly Linux kernel networking, socket, traffic-control, routing, audit, and ethtool types, plus a small set of exported audit symbols. The file is test data for ABI diff/suppression behavior, not executable source.

Important visible declarations include many `<class-decl>`, `<union-decl>`, `<enum-decl>`, `<typedef-decl>`, `<pointer-type-def>`, `<qualified-type-def>`, `<function-type>`, `<var-decl>`, and `<function-decl>` entries. The XML captures ABI-relevant facts: type IDs, sizes in bits, member offsets in bits, source file/line metadata, visibility, anonymous struct/union nesting, enum values, const/volatile qualifiers, pointer widths, and ELF symbol IDs.

Major visible type families:

- `include/uapi/linux/ethtool.h`: `ethtool_*` structs such as `ethtool_channels`, `ethtool_dump`, `ethtool_ts_info`, `ethtool_modinfo`, `ethtool_eee`, `ethtool_tunable`, `ethtool_link_settings`, `ethtool_fecparam`, and flow-match structs.
- `include/linux/netdevice.h`: `header_ops`, `netdev_hw_addr_list`, `netdev_rx_queue`, `rps_map`, `rps_dev_flow_table`, `rps_dev_flow`, `netdev_queue`, XPS/RPS maps, registration-state enums, per-CPU net stats, and TX queue metadata.
- `include/net/sock.h` and `include/linux/net.h`: large socket ABI surfaces including `sock`, `sock_common`, `proto`, `socket`, `proto_ops`, `socket_lock_t`, callback/function-pointer fields, socket state enum, and socket wait queue structures.
- `include/net/sch_generic.h`, `include/net/gen_stats.h`, and UAPI packet scheduler headers: `Qdisc`, `Qdisc_ops`, `Qdisc_class_ops`, `tcf_proto`, `tcf_proto_ops`, `tcf_chain`, `tcf_block`, `mini_Qdisc`, `tcmsg`, `tc_stats`, `gnet_dump`, and queue statistics.
- `include/net/fib_rules.h`, `include/net/flow.h`, `include/net/rtnetlink.h`: routing/rule and flow key structures such as `fib_rules_ops`, `fib_rule`, `fib_lookup_arg`, `flowi`, `flowi4`, `flowi6`, `flowidn`, `rtnl_link_ops`, and netlink policy data.
- `kernel/audit.h` / `kernel/audit.c`: `audit_state`, `audit_names`, `audit_cap_data`, syscall-specific anonymous audit context unions, `audit_proctitle`, exported `audit_enabled`, and exported functions `audit_log_start`, `audit_log_format`, `audit_log_task_context`, `audit_log_task_info`, `audit_log_end`, and `audit_log`.

Dependencies are represented by type-ID references rather than includes. Most declarations point back to Linux kernel headers via `filepath`, and cross-reference each other through `type-id-*`. Function-pointer-heavy structs such as `proto`, `proto_ops`, `Qdisc_ops`, `tcf_proto_ops`, `header_ops`, `fib_rules_ops`, and `rtnl_link_ops` depend on later `<function-type>` entries and pointer typedefs.

Integration role: this XML is an ABI fixture consumed by libabigail tests. It gives the diff engine a dense corpus with nested anonymous types, bitfields, flexible-array-like zero/offset-end members, UAPI structs, private kernel structs, callback tables, exported variables, and exported functions. That makes it useful for validating suppression rules and type comparison behavior across large C ABI graphs.

Risks and caveats:

- The chunk starts and ends mid-file, so some type definitions and surrounding corpus metadata are unavailable.
- Type IDs are local to the XML corpus; they should not be interpreted without the rest of the file.
- Several structs include anonymous unions/structs and bitfield-like offsets, which are easy places for ABI diff tools to misattribute changes.
- UAPI structures such as ethtool, rtnetlink, fib rules, sockets, and packet scheduler stats are ABI-sensitive because field size/order/offset changes can affect userspace contracts.
- Large callback tables encode ABI through function-pointer signatures; changes in parameter type IDs or return types are as important as member layout changes.

Study notes: read this as generated ABI metadata, not hand-authored source. The most important evidence is member order, `layout-offset-in-bits`, `size-in-bits`, `type-id` references, exported symbol declarations, and source `filepath`/line provenance. For suppression-test work, pay special attention to anonymous declarations, qualified pointer aliases, and exported `audit_*` symbols because they are likely comparison anchors in this corpus.
