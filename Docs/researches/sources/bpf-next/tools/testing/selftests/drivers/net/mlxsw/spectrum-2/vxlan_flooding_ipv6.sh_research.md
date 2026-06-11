# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/vxlan_flooding_ipv6.sh

Source group: `group-004612-32c0e2629cf6`
Grouped report: `Docs/researches/groups/group-004612-32c0e2629cf6_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/spectrum-2/vxlan_flooding_ipv6.sh`
- Purpose: tests IPv6 VxLAN flood-list handling on Spectrum-2, where each flood record stores up to four remote VTEPs; verifies flooding remains correct after deleting whole records and then individual remotes.
- Key symbols/config: builds `br0` + `vxlan0`, routes `2001:db8:2::/64` through `$rp2`, appends 16 all-zero FDB entries to `vxlan0 self dst ...`, and counts encapsulated packets via ingress `tc flower` filters on `$rp2`.
- Dependencies / study notes / risks: sources `tc_common.sh` and `lib.sh`; uses `MZ` and bridge FDB programming. Packet expectation arrays are the core study artifact because they encode the intended flood-list compaction semantics after record deletion.
