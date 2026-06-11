# Research: sources/bpf-next/net/batman-adv/hard-interface.h

Source group: `group-004027-087f3bbe2be4`
Grouped report: `Docs/researches/groups/group-004027-087f3bbe2be4_research.md`

## `sources/bpf-next/net/batman-adv/hard-interface.h`
- Purpose: hard-interface public API plus interface/broadcast state enums and primary-interface getter.
- Important symbols: `enum batadv_hard_if_state`, `enum batadv_hard_if_bcast`, enable/disable/MTU helpers, `batadv_hardif_put()`, and inline `batadv_primary_if_get_selected()`.
- Dependencies/integration: widely included by subsystems that need the current primary hard interface or need to manage hard-interface lifetime.
- Risks/study notes: `batadv_primary_if_get_selected()` returns a refcounted pointer from an RCU-protected field; misuse is an easy lifetime bug.
