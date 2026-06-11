## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is a partial view of a large libabigail ABI corpus XML file. It records DWARF-derived ABI declarations for an Android common-mainline Linux kernel build, mostly under `net/ipv4` and `net/ipv4/netfilter`. The file is test data, likely consumed by libabigail diff/suppression tests; visible content is declarative XML, not executable code.

Important visible structure:

- Repeated `<abi-instr>` blocks describe one compilation unit, with `version='1.0'`, `address-size='64'`, source `path`, and `language='LANG_C89'`.
- ABI entities include `<function-decl>`, `<var-decl>`, `<class-decl>`, `<union-decl>`, `<enum-decl>`, `<typedef-decl>`, `<pointer-type-def>`, `<qualified-type-def>`, `<array-type-def>`, and `<function-type>`.
- Type identity is by `type-id-*` references, so function signatures depend on previously or elsewhere declared type IDs.
- Exported symbols are tied to ELF names through `mangled-name` and `elf-symbol-id`.

Visible source areas and symbols include:

- IPv4 raw/UDP stack: `raw_hash_sk`, `raw_unhash_sk`, `__raw_v4_lookup`, `udp_lib_get_port`, `__udp4_lib_lookup`, `udp_sendmsg`, `udp_recv` helpers, `udp_prot`, `udp_table`, `udp_seq_ops`.
- UDP offload/tunnel support: `skb_udp_tunnel_segment`, `__udp_gso_segment`, `udp_gro_receive`, `udp_gro_complete`, `udp_sock_create4`, `setup_udp_tunnel_sock`, `udp_tunnel_xmit_skb`.
- ARP/ICMP/devinet: `arp_send`, `arp_create`, `arp_xmit`, `icmp_global_allow`, `__icmp_send`, `__ip_dev_find`, `inet_select_addr`, inet address notifier registration functions.
- Socket family glue: `inet_stream_ops`, `inet_dgram_ops`, `inet_bind`, `inet_listen`, `inet_release`, `inet_sendmsg`, `inet_recvmsg`, `inet_register_protosw`, `inet_gso_segment`, `inet_ctl_sock_create`.
- FIB/routing/nexthop: `fib_new_table`, `inet_addr_type*`, `fib_table_lookup`, `__fib_lookup`, `fib_nh_common_init`, `fib_add_nexthop`, `fib6_check_nexthop`, `nexthop_find_by_id`.
- Fragmentation/tunnels/GRE/XFRM: `inet_frags_init`, `inet_frag_find`, `inet_frag_queue_insert`, `ip_tunnel_lookup`, `ip_tunnel_xmit`, `ip_tunnel_init_net`, `gre_add_protocol`, `gre_parse_header`, `xfrm4_tunnel_register`.
- Netfilter: `ip_route_me_harder`, `nf_defrag_ipv4_enable`, `nf_sk_lookup_slow_v4`, `nf_tproxy_get_sock_v4`, `nf_send_reset`, `nf_send_unreach`, `ipt_do_table`, `arpt_do_table`, table registration/unregistration functions.

Important ABI data/configuration visible:

- Several UAPI/kernel structs are captured with explicit bit sizes and member offsets, including `udphdr`, `icmp_err`, `inet_protosw`, `fib_dump_filter`, `fib_result`, `ip_tunnel`, `ip_tunnel_parm`, `udp_port_cfg`, `udp_tunnel_sock_cfg`, `ipt_replace`, `ipt_entry`, `ipt_ip`, `arpt_replace`, `arpt_entry`, and `arpt_arp`.
- Some flexible/infinite arrays appear, e.g. iptables/arptables `entries`, represented with `size-in-bits='infinite'`.
- Bitfield-like members appear with unusual bit offsets, e.g. `fib6_config.fc_delete_all_nh`, `nl_info.skip_notify`, and UDP tunnel checksum flags.
- Anonymous unions are frequent and are assigned generated IDs, which matters for ABI matching.

Dependencies and integration role:

- The XML depends on libabigail’s ABI XML schema and type-ID graph semantics.
- The declarations model ABI across Linux networking headers and implementation files, including UAPI headers under `include/uapi`.
- In the test suite, this file acts as a “new” ABI snapshot for comparison against another snapshot and suppression rules, so exact symbol names, type IDs, offsets, and source locations are significant.

Risks and gotchas:

- This chunk starts and ends mid-file; type definitions referenced by many `type-id-*` values may be outside the visible range.
- Editing type IDs, offsets, sizes, or symbol names manually is high risk because references must remain globally consistent across the XML.
- Source file paths are absolute build paths from `/ws/android/kernel/aosp/common-mainline/common/...`; tests may rely on exact path strings.
- ABI-sensitive structs with UAPI layout, flexible arrays, anonymous unions, and function-pointer typedefs are especially fragile for diff behavior.
- Duplicate-looking anonymous union names are distinguished by generated IDs, not by C names.

Study notes:

- Read each `<abi-instr>` as one compilation unit’s ABI contribution.
- For function ABI, focus on `name`, `elf-symbol-id`, parameter order, parameter `type-id`, and return `type-id`.
- For data layout ABI, focus on `size-in-bits`, member order, `layout-offset-in-bits`, and member type IDs.
- For test maintenance, prefer regenerating this XML from the intended binary/debug info instead of hand-editing unless the change is tiny and fully traceable.
