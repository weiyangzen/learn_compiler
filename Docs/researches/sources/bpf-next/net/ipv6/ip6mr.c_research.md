# Research: sources/bpf-next/net/ipv6/ip6mr.c

Source group: `group-004079-38d75cfefc6e`
Grouped report: `Docs/researches/groups/group-004079-38d75cfefc6e_research.md`

## `sources/bpf-next/net/ipv6/ip6mr.c`
- Purpose: IPv6 multicast routing subsystem: multicast routing tables, VIF management, MFC cache management, unresolved-cache queueing, PIM register support, netlink/proc introspection, and socket/ioctl control plane.
- Important symbols:
  - Table/rules: `ip6mr_new_table`, `ip6mr_rules_init`, `ip6mr_fib_lookup`, and the `mr_table_ops` setup determine single-table vs multi-table behavior.
  - Cache management: `ip6mr_cache_find*`, `ip6mr_cache_alloc*`, `ip6mr_mfc_add`, `ip6mr_mfc_delete`, `ip6mr_cache_unresolved`, `ip6mr_cache_resolve`.
  - Timed unresolved handling uses `mfc_unres_lock`, `ipmr_do_expire_process`, and `ipmr_expire_process`.
  - Forwarding datapath is `ip6_mr_input` / `ip6_mr_output` with `ip6_mr_forward`, `ip6_mr_output_finish`, `ip6mr_prepare_xmit`, `ip6mr_forward2`, `ip6mr_output2`.
  - VIF management is `mif6_add` / `mif6_delete`; PIM register device support is behind `CONFIG_IPV6_PIMSM_V2`.
  - User interfaces span raw-socket sockopts (`ip6_mroute_setsockopt`/`getsockopt`), ioctl/compat ioctl, rtnetlink route get/dump, and `/proc/ip6_mr_*`.
- Dependencies/integration:
  - Builds on generic multicast-routing helpers (`mr_table`, `mr_mfc`, notifier helpers), fib rules, rtnetlink, procfs, raw ICMPv6 control sockets, and the IPv6 output path.
  - Visible forwarding hook back into normal transmission is `ip6_output`.
- Risks:
  - Locking is layered: `mrt_lock` for table/vif/cache state, `mfc_unres_lock` for unresolved queue, plus RCU for datapath reads. Changes here can easily introduce races.
  - Cache semantics distinguish resolved `(S,G)`, wildcard `(*,G)`/`(*,*)`, and unresolved entries; forwarding behavior changes materially between them.
  - PIM register handling rewrites packet layout and depends on checksum/length validation.
- Study notes: start with table/VIF/cache data structures, then read unresolved-cache flow, then the forwarding logic. The forwarding code is easier once `mfc_parent`, TTL thresholds, and VIF indices are understood.
