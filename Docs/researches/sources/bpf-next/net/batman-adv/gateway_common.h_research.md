# Research: sources/bpf-next/net/batman-adv/gateway_common.h

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/gateway_common.h`
- Purpose: shared gateway declarations and simple enums/constants.
- Important symbols: `enum batadv_bandwidth_units`, string constants for gateway modes, and init/container-update/free prototypes.
- Dependencies/integration: small coordination header used by gateway core and configuration/reporting code.
- Risks/study notes: mostly declarative; mode names are ABI-adjacent user-facing strings.
