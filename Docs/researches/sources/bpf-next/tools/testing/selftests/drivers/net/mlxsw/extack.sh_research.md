# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/extack.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/extack.sh`
- Purpose: negative tests for operations expected to emit mlxsw extended-ack errors.
- Key symbols/config: covers `NETDEV_PRE_UP` rejection for VXLAN TTL mismatch, VXLAN VLAN mapping without `noudpcsum`, bridge creation with unsupported VXLAN settings, and the “only one VLAN-aware bridge” restriction.
- Dependencies/integration: only uses `lib.sh` plus raw `ip link` / `bridge` commands, with stderr grep for `mlxsw_spectrum`.
- Risks/study notes: brittle by design with respect to extack text changes, but useful for documenting unsupported configuration rules enforced by the driver.
