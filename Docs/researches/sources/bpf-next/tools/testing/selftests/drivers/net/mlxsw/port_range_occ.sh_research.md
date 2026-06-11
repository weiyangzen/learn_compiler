# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/port_range_occ.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/port_range_occ.sh`
- Purpose: checks that equivalent source/destination port-range matches share the same hardware range registers across IPv4/IPv6 and TCP/UDP.
- Key symbols/config: `port_range_occ_get()` reads devlink resource occupancy for `port_range_registers`; the test adds four flower rules and expects occupancy to rise by exactly two.
- Dependencies/integration: uses `devlink_lib.sh`, clsact on a single switch port, and tc flower offload.
- Risks/study notes: this is a pure resource-accounting test. It assumes the driver deduplicates by range value independent of protocol family and L4 protocol.
