## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

Partial ABI corpus in libabigail XML format. This chunk records exported ELF symbols, C declarations, struct/union layouts, typedefs, function pointer signatures, source paths, and bit offsets for a 64-bit Linux-kernel-like ABI surface. It is test data, not executable source; its value is in stable ABI comparison and suppression behavior.

Important visible areas:

- IPv6/XFRM routing and tunnel APIs: `inet6_csk_route_req`, `inet6_csk_xmit`, `xfrm6_rcv*`, `xfrm6_protocol_register/deregister`, `xfrm6_tunnel_register/deregister`, `xfrm6_tunnel_spi_lookup`, `ip6_tnl_*`.
- IPv6 netfilter/ip6tables ABI: `__nf_ip6_route`, `ip6_route_me_harder`, `br_ip6_fragment`, `ip6t_do_table`, `ip6t_register_table`, `nf_ct_frag6_gather`, `nf_tproxy_*`, `nf_reject_*`.
- IPv6 core helpers: `ipv6_stub` layout, global IPv6 addresses like `in6addr_loopback`, notifier APIs, extension-header parsing, checksum helpers, ICMP sender registration, local output, protocol/offload registration, socket lookup/hash helpers.
- Bridge networking ABI: `nf_br_ops`, `br_fdb_find_port`, `br_forward`, `br_handle_frame_finish`, multicast query helpers, and large `net_bridge` / `net_bridge_port` layouts with timer, multicast, STP, and FDB fields.
- Bluetooth ABI: `bt_sock_*` helpers, `bt_debugfs`, very large `hci_dev` and `hci_conn` layouts, HCI lifecycle APIs such as `hci_alloc_dev`, `hci_register_dev`, `hci_recv_frame`, `hci_cmd_sync`, plus callback/function-pointer type declarations.

Key ABI-sensitive configurations are encoded as `size-in-bits`, `layout-offset-in-bits`, pointer widths, anonymous union/enum shapes, and exported `elf-symbol-id`s. UAPI-facing structures such as `ip6t_replace`, `ip6t_entry`, `ip6t_ip6`, `br_mcast_stats`, and Bluetooth address/HCI structs are especially sensitive because layout drift changes ABI comparison output.

Dependencies are represented by referenced source/header paths and `type-id` links rather than includes: examples include `include/net/xfrm.h`, `include/uapi/linux/netfilter_ipv6/ip6_tables.h`, `include/net/ipv6_stubs.h`, `net/bridge/br_private.h`, `include/net/bluetooth/hci_core.h`, and `include/net/bluetooth/l2cap.h`.

Integration role: this XML chunk feeds libabigail tests that compare ABI declarations across corpora. It provides broad coverage of networking symbol exports, nested structs, anonymous unions/enums, function pointers, global variables, variadic functions, and flexible/infinite arrays.

Risks/study notes:

- The chunk begins and ends mid-document, so surrounding XML context and earlier/later type definitions are unavailable.
- `type-id-*` references are meaningful only within the complete XML file.
- Many structs are huge and offset-heavy; small source changes could produce noisy ABI diffs.
- Study the relationship between `abi-instr path`, `filepath`, `elf-symbol-id`, and type layout records; that is the core libabigail comparison surface visible here.
