## `sources/libabigail/tests/data/test-diff-suppr/test46-PR25128-new.xml`

This chunk is part of a large libabigail ABI XML fixture, apparently the “new” side of a diff/suppression test for PR25128. It records DWARF-derived ABI artifacts for Linux/Android kernel objects, grouped by `<abi-instr>` compilation unit paths. The visible data is declarative: type declarations, struct layouts, enum values, pointer/qualified type aliases, function declarations, and function pointer signatures.

Important visible ABI areas:

- Bluetooth HCI/L2CAP:
  - `net/bluetooth/hci_conn.c` exposes `l2cap_conn`, `hci_chan`, `l2cap_chan`, `l2cap_seq_list`, `l2cap_ops`.
  - Exported/global functions include `hci_get_route`, `hci_conn_security`, `hci_conn_check_secure`, `hci_conn_switch_role`.
  - `l2cap_ops` is a callback table with operations such as `new_connection`, `recv`, `teardown`, `close`, `state_change`, `alloc_skb`.
  - `l2cap_chan` is layout-heavy and ABI-sensitive, with state, addresses, MTU/credits, timers, queues, lists, data pointer, ops pointer, and lock fields.

- Bluetooth management/socket/core helpers:
  - `hci_sock.c` defines `hci_mgmt_chan` and `hci_mgmt_handler`, plus `hci_mgmt_chan_register` / `hci_mgmt_chan_unregister`.
  - `l2cap_core.c` defines `l2cap_user` and exported channel/connection lifecycle APIs such as `l2cap_chan_create`, `l2cap_chan_put`, `l2cap_chan_close`, `l2cap_register_user`, `l2cap_conn_get`, `l2cap_chan_send`, `l2cap_chan_connect`.
  - `l2cap_sock.c` exposes `l2cap_is_socket`.
  - `lib.c` exposes Bluetooth utility/logging APIs: `baswap`, `bt_to_errno`, `bt_info`, `bt_warn`, `bt_err`, `bt_err_ratelimited`.
  - `hci_request.c` exposes synchronous command helpers `__hci_cmd_sync_ev` and `__hci_cmd_sync`.

- L2TP core:
  - `net/l2tp/l2tp_core.c` defines core ABI structs `l2tp_tunnel`, `l2tp_session`, `l2tp_stats`, `l2tp_tunnel_cfg`, `l2tp_session_cfg`.
  - Visible enums include `l2tp_encap_type` and `l2tp_pwtype`.
  - Exported functions cover tunnel/session lookup, creation, registration, deletion, receive, transmit, and header setup: `l2tp_tunnel_get`, `l2tp_session_get`, `l2tp_session_register`, `l2tp_recv_common`, `l2tp_xmit_skb`, `l2tp_tunnel_create`, `l2tp_session_create`, etc.
  - Struct layouts include bitfields such as `recv_seq`, `send_seq`, `lns_mode`, and UDP checksum flags. Those are especially layout-sensitive in ABI comparison.

- Wireless cfg80211:
  - `net/wireless/core.c` begins a very large ABI section for cfg80211 wireless types.
  - Major visible structs include `wiphy`, `wireless_dev`, `cfg80211_ops`, `cfg80211_sched_scan_request`, `cfg80211_bss`, `cfg80211_internal_bss`, channel/rate/capability structs, regulatory structs, WoWLAN structs, vendor command structs, and PMSR capability structs.
  - Visible enums include `cfg80211_signal_type`, `nl80211_iftype`, `nl80211_band`, `nl80211_chan_width`, `nl80211_dfs_state`, regulatory initiator/hint/DFS-region enums, and key/channel modes.
  - `cfg80211_ops` is a large function-pointer table. The chunk shows callbacks for suspend/resume, virtual interface management, key management, AP/station/mesh operations, scan/auth/assoc/connect/disconnect, IBSS, power, and more before the chunk cuts off.

Dependencies are represented by `type-id-*` references rather than resolved source includes. The visible ABI depends heavily on Linux kernel networking primitives: `sk_buff`, `sock`, `net_device`, `list_head`, `hlist_node`, `rb_node`, timers, work structs, locks, RCU callbacks, atomic/refcount-like objects, and UAPI enum definitions from Bluetooth, L2TP, nl80211, cfg80211, and regulatory headers.

Integration role: this file is test input for libabigail’s ABI reader/diff machinery. It captures the expected “new” ABI surface for a kernel-like corpus, so downstream tests can compare type layouts, function signatures, symbol identities, and suppression behavior. The dense use of callback tables, anonymous structs/unions, bitfields, flexible/infinite arrays, and repeated type references makes it useful coverage for ABI diff edge cases.

Risks and study notes:

- Do not treat `type-id-*` names as stable semantic names; they are local XML identifiers used to connect declarations.
- Layout offsets are in bits, not bytes.
- Some structs include flexible/infinite array members, e.g. `priv` fields and regulatory rule arrays; these require special ABI handling.
- Several fields have suspicious-looking small offsets such as `31`, `30`, `29`, `7`, `6`, etc.; these are bitfields, not malformed byte offsets.
- Anonymous unions/structs from `skbuff.h` appear multiple times with generated names. Diff logic must avoid overfitting to generated anonymous names.
- This is a partial chunk ending mid-`cfg80211_ops`; any notes about later wireless callbacks or the XML document terminator would be inference beyond the prompt.
