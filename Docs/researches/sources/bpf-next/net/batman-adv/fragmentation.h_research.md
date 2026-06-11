# Research: sources/bpf-next/net/batman-adv/fragmentation.h

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/fragmentation.h`
- Purpose: public fragmentation API and timeout predicate for per-originator fragment chains.
- Important symbols: `batadv_frag_purge_orig`, `batadv_frag_skb_fwd`, `batadv_frag_skb_buffer`, `batadv_frag_send_packet`, and inline `batadv_frag_check_entry()`.
- Dependencies/integration: used by receive/forward logic and originator cleanup code.
- Risks/study notes: timeout only checks non-empty chains; callers still own locking and purge policy selection.
