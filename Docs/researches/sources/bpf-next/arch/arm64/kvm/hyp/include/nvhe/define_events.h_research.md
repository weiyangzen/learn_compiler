# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/define_events.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/define_events.h`
- Purpose: macro expansion site that allocates one `hyp_event_id` object per hyp trace event definition.
- Important symbols/config:
  redefines `HYP_EVENT` to place `hyp_event_id_*` in `.hyp.event_ids.*`, then includes `asm/kvm_hypevents.h`.
- Dependencies/integration:
  build-time companion to `nvhe/trace.h`/`nvhe/events.c`; event descriptors are later toggled/enumerated at runtime.
- Risks:
  section naming and inclusion discipline are part of the tracing ABI between host and hyp.
- Study notes:
  pure metaprogramming header; important mostly for understanding where event-id arrays come from.
