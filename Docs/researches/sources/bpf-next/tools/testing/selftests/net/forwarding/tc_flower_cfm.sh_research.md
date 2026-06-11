# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/tc_flower_cfm.sh

Source group: `group-004644-6a76c242f0f2`
Grouped report: `Docs/researches/groups/group-004644-6a76c242f0f2_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/tc_flower_cfm.sh`
Purpose: flower classifier tests for CFM (Connectivity Fault Management) protocol fields.

Important symbols/configuration: `generate_cfm_hdr()` synthesizes the first 4 bytes of a CFM header from MD level, opcode, flags, and TLV offset; tests cover matching on `cfm op`, `cfm mdl`, and their combination.

Dependencies: `tc_common.sh`, `lib.sh`, raw Ethernet frame generation via `mausezahn`.

Integration role: focused parser validation for the `protocol cfm` flower path.

Risks/study notes: all packets are raw EtherType `0x8902`; since only the fixed header prefix is built, this file is specifically about classifier extraction, not protocol correctness beyond those bytes.
