## `sources/libabigail/tests/data/test-diff-suppr/test45-abi.xml`

This chunk is a partial ABI XML fixture, not executable source. It records libabigail’s model of exported C ABI from Linux networking-related translation units, with `abi-instr` blocks for Bluetooth, L2TP, and wireless/cfg80211 code. The path suggests it is test data for ABI diff suppression behavior.

Important visible symbols include Bluetooth exports such as `hci_get_route`, `hci_conn_security`, `hci_mgmt_chan_register`, `l2cap_chan_create`, `l2cap_chan_connect`, `l2cap_register_user`, `bt_info`, `bt_warn`, `bt_err`, and synchronous HCI command helpers `__hci_cmd_sync_ev` / `__hci_cmd_sync`. The L2TP block exposes core tunnel/session lifecycle and packet-path APIs including `l2tp_tunnel_create`, `l2tp_tunnel_register`, `l2tp_tunnel_delete`, `l2tp_session_create`, `l2tp_session_register`, `l2tp_recv_common`, `l2tp_udp_encap_recv`, and `l2tp_xmit_skb`.

The chunk also contains many ABI-relevant type layouts: `hci_mgmt_chan`, `hci_mgmt_handler`, `l2cap_user`, `l2tp_tunnel`, `l2tp_session`, `l2tp_tunnel_cfg`, `l2tp_session_cfg`, `wiphy`, `wireless_dev`, `cfg80211_ops`, `cfg80211_ap_settings`, `station_parameters`, and many cfg80211/nl80211 helper structs/enums. These entries preserve field names, bit offsets, sizes, enum values, pointer/function-pointer type IDs, source file paths, and line numbers.

Dependencies are encoded through referenced kernel header paths and unresolved `type-id-*` links. Visible headers include `include/net/bluetooth/*`, `include/net/cfg80211.h`, `include/uapi/linux/nl80211.h`, `include/uapi/linux/l2tp.h`, `include/linux/skbuff.h`, `include/linux/ieee80211.h`, and `include/net/regulatory.h`. Many referenced type IDs are defined outside this chunk, so parameter concrete types can only be partially resolved here.

Integration role: this file acts as a stable ABI snapshot for libabigail tests. The declarations let test code compare ABI changes in exported functions, struct layout, enum values, flexible arrays, anonymous structs/unions, function-pointer callbacks, and kernel-style bitfields.

Risks and study notes: preserve numeric layout data exactly. Several structs contain flexible/infinite arrays, anonymous unions, overlapping offsets, and bitfield-like members with offsets such as `31`, `30`, or `7`; these are ABI facts, not formatting errors. Because this is a partial chunk, avoid renaming or deduplicating `type-id-*` references without checking the full XML.
