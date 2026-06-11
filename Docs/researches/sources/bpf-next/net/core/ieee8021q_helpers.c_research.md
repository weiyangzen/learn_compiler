# Research: sources/bpf-next/net/core/ieee8021q_helpers.c

Source group: `group-004048-0d449f8275ac`
Grouped report: `Docs/researches/groups/group-004048-0d449f8275ac_research.md`

## `sources/bpf-next/net/core/ieee8021q_helpers.c`
Purpose: map IEEE 802.1Q traffic types to traffic classes by queue count, and map IETF DSCP values to IEEE 802.1Q traffic types. Important symbols: the static `ieee8021q_{1..8}queue_tt_tc_map[]` tables encode Annex I examples from IEEE 802.1Q-2022; `TT_MAP_SIZE_OK()` compile-time asserts full TT coverage; `ieee8021q_tt_to_tc()` validates TT and queue count before table lookup; `ietf_dscp_to_ieee8021q_tt()` implements an RFC8325-inspired DSCP classification with a fallback macro for unmapped DSCPs. Dependencies/config: uses `net/dscp.h`, `net/ieee8021q.h`, compile-time array sizing, and printk for invalid inputs. Integration role: common policy helper for queue selection/QoS classification code that wants standard-ish defaults without hardcoding tables. Risks/study notes: behavior for unsupported queue counts is a hard `-EINVAL`; DSCP mapping is explicitly heuristic rather than standards-mandated, so callers should treat it as a default policy, not normative truth.
