# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_reserved.sh

Source group: `group-004645-168e92de321c`
Grouped report: `Docs/researches/groups/group-004645-168e92de321c_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/vxlan_reserved.sh`
Purpose: Negative/compatibility test for handling VXLAN reserved header bits and the `reserved_bits` device configuration mask.

Important symbols/configuration: `vxlan_header_bytes` builds raw 8-byte VXLAN headers bit-by-bit, always setting I-bit 4 and encoding the supplied VNI. `vxlan_all_reserved_bits` enumerates all non-I, non-VNI reserved bit positions. `vxlan_ping_do` injects crafted UDP/VXLAN/ICMP packets with custom VXLAN headers. `vxlan_device_add` can set a `reserved_bits` bitmap on `vx1`. `default_test`, `plain_test`, and `reserved_*_test` compare delivered packets on `$h1` against `vx1 rx errors`.

Dependencies: `lib.sh`, `ip`, `tc`, `$MZ`.

Integration role: Focused protocol-compliance/self-protection test ensuring the VXLAN receiver drops packets carrying disallowed reserved bits unless explicitly permitted.

Risks: Bitmask inversion in `reserved_test` is subtle: it computes a mask of allowed reserved positions by negating a synthetic header template. Misreading the mask logic would lead to wrong expectations about which mangled packets should pass.

Study notes: The test demonstrates that the kernel exposes a per-device `reserved_bits` accept-mask, not just hardcoded strict parsing.
