# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/q_in_q_veto.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/q_in_q_veto.sh`
- Purpose: negative/extack test suite for unsupported 802.1ad / Q-in-Q-related configurations.
- Key symbols/config: covers creating `802.1ad` uppers on front-panel ports, bridge ports, LAGs, and bridges; enslaving devices with VLAN uppers to 802.1ad bridges; assigning IPs to 802.1ad bridges; and bridge protocol switching.
- Dependencies/integration: only `lib.sh` and standard `ip`/`bridge`/bonding operations.
- Risks/study notes: this file documents driver policy boundaries well. Many checks are extack-string based, so wording changes can break tests even if semantics stay correct.
