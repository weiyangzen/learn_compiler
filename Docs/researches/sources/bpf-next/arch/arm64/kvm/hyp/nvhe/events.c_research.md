# Research: sources/bpf-next/arch/arm64/kvm/hyp/nvhe/events.c

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/nvhe/events.c`
- Purpose: runtime event-enable hook for nVHE tracing.
- Important symbols/config:
  `__tracing_enable_event(unsigned short id, bool enable)`.
- Dependencies/integration:
  indexes `__hyp_event_ids_start/end`, maps the target atomic flag through EL2 fixmap, updates enable state, unmaps.
- Risks:
  bounds-checks `id`, but assumes event array ordering matches external IDs.
  fixmap mapping is transient and required because event metadata may not be directly writable in current mapping context.
- Study notes:
  very small but shows the host-to-hyp control path for enabling individual EL2 trace events.
