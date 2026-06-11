# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_metadata.c

Source group: `group-004590-e88cb5a2d521`
Grouped report: `Docs/researches/groups/group-004590-e88cb5a2d521_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/xdp_metadata.c`
- Purpose: full-stack test of XDP metadata capture and AF_XDP metadata exchange, including timestamps, hash/VLAN info, TX checksum/timestamp offload, dev-bound program restrictions, devmap/progmap restrictions, and freplace on a device-bound program.
- Important symbols/config: `struct xsk` wraps AF_XDP rings; `open_xsk()`, `generate_packet()`, `complete_tx()`, and `verify_xsk_metadata()` implement the user-space AF_XDP side; the main test sets up TX/RX namespaces, veth+VLAN, attaches dev-bound XDP programs, populates an XSKMAP, validates metadata for AF_XDP-originated and inet-originated traffic, then loads `xdp_metadata2` freplace.
- Dependencies/integration: uses `xdp_metadata.skel.h`, `xdp_metadata2.skel.h`, `xsk.h`, AF_XDP/libxdp APIs, network helpers, and kernel metadata ABI in `xdp_metadata.h`.
- Risks/study notes: this is one of the denser integration tests in the set; it mixes device-bound verifier rules with live XSK data-path behavior. Several assertions depend on exact checksum, VLAN TCI/proto, and presence/absence of RSS hash metadata depending on packet source.
