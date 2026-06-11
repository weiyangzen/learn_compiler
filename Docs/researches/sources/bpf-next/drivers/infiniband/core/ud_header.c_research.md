# Research: sources/bpf-next/drivers/infiniband/core/ud_header.c

Source group: `group-001969-ae5f745e3ce9`
Grouped report: `Docs/researches/groups/group-001969-ae5f745e3ce9_research.md`

## `sources/bpf-next/drivers/infiniband/core/ud_header.c`
Purpose: packing and initialization helpers for Unreliable Datagram wire headers across IB, RoCE/Ethernet, VLAN, IPv4, IPv6/GRH, UDP, BTH, and DETH layouts.

Important symbols/configuration:
- `STRUCT_FIELD(...)` and the static `ib_field` tables (`lrh_table`, `eth_table`, `vlan_table`, `ip4_table`, `udp_table`, `grh_table`, `bth_table`, `deth_table`) define bit/word packing schemas for `ib_pack()`.
- `ib_ud_ip4_csum()`: computes IPv4 checksum from unpacked header fields.
- `ib_ud_header_init()`: derives lengths, next-header values, opcode, padding, and presence flags from payload/header options.
- `ib_ud_header_pack()`: serializes the selected headers into a contiguous wire buffer and returns byte length.

Dependencies:
- `rdma/ib_pack.h` packing ABI.
- Protocol constants from Ethernet/IP and IB header size macros like `IB_LRH_BYTES`, `IB_GRH_BYTES`, `IB_BTH_BYTES`.

Integration role:
- Shared serialization utility for code that needs to construct UD packets in exact wire format without open-coding bit layouts.
- Encodes mixed transport cases: pure IB LRH/GRH, RoCE-style Ethernet/VLAN/IP/UDP, and immediate-data variants.

Risks:
- Header combinations are validated only lightly; e.g. UDP without IP is rejected, but callers still control many semantic fields afterward.
- Length fields intentionally include ICRC/padding in specific ways; changing those calculations risks wire incompatibility.
- `grh_present = grh_present && !ip_version` means IPv6-over-IP and GRH are mutually normalized; callers must understand that collapse.

Study notes:
- The static `ib_field` tables are the real ABI contract here; they map unpacked structs to wire offsets bit-by-bit.
- `ib_ud_header_init()` is mostly policy/defaulting, while `ib_ud_header_pack()` is pure serialization.
