# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_locked_port.sh

Source group: `group-004641-4a7789fa2077`
Grouped report: `Docs/researches/groups/group-004641-4a7789fa2077_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_locked_port.sh`
- Purpose: validates locked bridge ports, static FDB authorization, and MAC Authentication Bypass (MAB) behavior.
- Important symbols/configuration: tests cover plain IPv4/IPv6 locking, VLAN locking, MAB enablement, roaming restrictions, config validation, flush semantics, and redirected traffic; key bridge controls are `locked`, `learning`, and `mab`.
- Dependencies: forwarding `lib.sh`; `bridge`; `$MZ`; `tc` for redirect testing.
- Integration role: exercises bridge port security features by checking that traffic is blocked until an authorized FDB entry exists, that MAB creates temporary locked entries, and that these entries behave correctly under roaming, disable, and redirect cases.
- Risks: correctness depends on implicit learning/FDB timing and on exact bridge FDB flags such as `locked`. Some tests toggle multiple port attributes at once, so failures can be hard to localize without verbose tracing.
- Study notes: the script’s central pattern is “generate traffic from a locked edge -> inspect FDB -> upgrade or clear authorization”. The `locked_port_mab_roam()` and `locked_port_mab_flush()` cases are the most informative for lifecycle semantics.
