# Research: sources/bpf-next/net/core/selftests.c

Source group: `group-004051-d8fbec717164`
Grouped report: `Docs/researches/groups/group-004051-d8fbec717164_research.md`

## `sources/bpf-next/net/core/selftests.c`
Purpose: generic PHY/MAC loopback selftest helpers used by networking drivers, centered on constructing synthetic Ethernet/IPv4/TCP/UDP packets and validating their looped-back reception.

Important symbols/configuration:
- Packet builder: `net_test_get_skb()` creates Ethernet + IPv4 + TCP/UDP + `netsfhdr` test frames, with optional padding to `max_size` and optional bad TCP checksum injection.
- Validation path: `net_test_loopback_validate()` checks MAC addresses, protocol, destination port, magic, packet id, and checksum handling result.
- Test executor: `__net_test_loopback()` registers a temporary `packet_type`, transmits with `dev_direct_xmit()`, and waits for completion.
- Test cases: carrier presence, PHY presence, PHY loopback enable/disable, UDP, MTU-sized UDP, TCP, and bad-checksum TCP.
- Public API: `net_selftest()`, `net_selftest_get_count()`, `net_selftest_get_strings()`.

Dependencies/integration:
- Uses `phy_loopback()`, `dev_direct_xmit()`, packet taps via `dev_add_pack()/dev_remove_pack()`, checksum helpers (`tcp_v4_check`, `udp4_hwcsum`, `skb_checksum_help`), and ethtool test reporting.
- Intended as a common library for drivers exposing ethtool offline selftests.

Risks:
- `net_test_next_id` is a module-global `u8`; IDs wrap after 255 and are not synchronized, so concurrent/self-overlapping test sessions could confuse matching.
- Validation accepts bad-TCP-checksum loopback if the stack does not mark it `CHECKSUM_UNNECESSARY`; hardware may also drop such frames and yield `-ETIMEDOUT`, which is treated as an informative outcome by the test comment.
- The validator has VLAN-awareness only via `tpriv->double_vlan` offset adjustment visible here; any other encapsulation is out of scope.
- Offline-only enforcement is strict: `net_selftest()` rejects non-`ETH_TEST_FL_OFFLINE`.

Study notes:
- The custom `netsfhdr` marker is the anchor for matching received packets to generated tests.
- The bad-checksum TCP test is especially useful for RX checksum offload debugging; its comment documents expected interpretations clearly.
