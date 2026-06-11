## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is a partial ABIXML type graph used as libabigail test data. The path places it under `tests/data/test-diff-suppr`, and the filename marks it as the “new” side of a PR25128 diff/suppression fixture. The visible XML records kernel ABI metadata: declarations, member offsets, sizes, source file paths, line/column locations, and `type-id` references.

Important visible symbols are mostly Linux networking and BPF ABI types:

- Netlink/link-layer structs: `ifla_vf_info`, `ifla_vf_stats`, `ndmsg`, `netlink_callback`, `nlmsghdr`, `netdev_phys_item_id`, `header_ops`.
- BPF/XDP structs and enums: `netdev_bpf`, `bpf_netdev_command`, `bpf_prog`, `bpf_prog_aux`, `bpf_prog_ops`, `bpf_attr`, `bpf_map`, `bpf_map_ops`, `bpf_map_type`, `bpf_prog_type`, `bpf_attach_type`, `bpf_insn`, `bpf_offloaded_map`, `bpf_map_dev_ops`, `xdp_frame`, `xdp_mem_info`, `xdp_rxq_info`.
- Ethtool ABI surface: `ethtool_ops` plus many UAPI request/response structs such as `ethtool_drvinfo`, `ethtool_coalesce`, `ethtool_ringparam`, `ethtool_rxnfc`, `ethtool_rx_flow_spec`, `ethtool_flow_union`, `ethtool_link_ksettings`, and `ethtool_fecparam`.
- Traffic-control/socket internals: `mini_Qdisc`, `tcf_proto`, `tcf_result`, `tcf_proto_ops`, `sock`, `sock_common`, `proto`.

The most ABI-relevant configuration is encoded in attributes like `size-in-bits`, `layout-offset-in-bits`, `is-struct`, `is-anonymous`, `visibility`, and the cross-reference `type-id` graph. Anonymous unions/structs are heavily used, especially in `netdev_bpf`, `bpf_attr`, `tcf_result`, `sock`, and `sock_common`; these are important because layout-compatible changes may still appear as large nested XML diffs.

Dependencies are represented by source paths and type references rather than includes. The visible declarations come from Linux kernel headers under `/ws/android/kernel/aosp/common-mainline/common/include/...`, spanning `uapi/linux/bpf.h`, `linux/bpf.h`, `linux/netdevice.h`, `linux/ethtool.h`, `net/sock.h`, `net/sch_generic.h`, and `net/xdp.h`.

Integration role: this file is not executable code; it is serialized ABI input/expected data for libabigail tests. It likely lets ABI comparison tooling exercise suppression behavior against a large, realistic kernel type corpus with complex structs, nested anonymous types, bitfields, unions, flexible-array-like trailing members, and function-pointer operation tables.

Risks and study notes:

- The chunk begins mid-element and ends before the file closes, so root metadata, corpus context, symbols before/after this range, and test expectations are unavailable.
- Editing by hand is risky: changing offsets, sizes, `type-id`s, or anonymous type ordering can invalidate ABI graph consistency.
- `bpf_attr`, `ethtool_ops`, `sock`, and `proto` are high-value study targets because they combine UAPI-facing layout, kernel-internal function pointers, and many cross-referenced types.
- Bitfield-looking offsets such as `skc_reuse`, `skc_reuseport`, `sk_txtime_*`, and `bpf_prog` flags are especially sensitive for ABI diff noise and suppression matching.
