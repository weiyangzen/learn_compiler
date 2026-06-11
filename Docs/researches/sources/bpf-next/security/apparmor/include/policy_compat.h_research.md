# Research: sources/bpf-next/security/apparmor/include/policy_compat.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/policy_compat.h`
Purpose: version/ABI compatibility helpers for older packed policy formats.

Important symbols/configuration: version constants `v5`..`v9`, ABI flag masks, and conversion entry points for xmatch/policy/file compatibility mapping.

Dependencies/integration: used during policy unpack/load before mediation structures are consumed.

Risks: compatibility mapping changes semantics of loaded policy, so ABI versioning directly affects runtime behavior.

Study notes: `v9` is called out as the point where xbits become permission bits in the policydb.
