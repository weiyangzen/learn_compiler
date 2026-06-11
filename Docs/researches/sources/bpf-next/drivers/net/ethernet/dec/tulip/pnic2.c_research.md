# Research: sources/bpf-next/drivers/net/ethernet/dec/tulip/pnic2.c

Source group: `group-002444-23d960311936`
Grouped report: `Docs/researches/groups/group-002444-23d960311936_research.md`

## `sources/bpf-next/drivers/net/ethernet/dec/tulip/pnic2.c`
- Purpose: PNIC-II-specific autonegotiation/link-management implementation, based directly on comments extracted from a sparse datasheet.
- Important symbols: `pnic2_start_nway()`, `pnic2_lnk_change()`, `pnic2_timer()`. The top-of-file CSR6/CSR12/CSR14 commentary is effectively part of the implementation contract.
- Dependencies/integration: called from `tulip_core.c` during startup and via `tp->link_change`; uses Tulip RX/TX restart helpers and Tulip media naming/state fields.
- Risks: nearly all behavior depends on hard-coded bit masks and handwritten CSR programming sequences. Fallback behavior after failed autonegotiation is intentionally weak (“for now default”), so this path is fragile. `pnic2_timer()` currently just logs and rearms, so most real work happens in interrupt/link-change paths.
- Study notes: treat the comment block as the decoding key. The flow is `start_nway` -> `lnk_change` success/failure -> restart or fallback based on link-beat bits in `CSR12`.
