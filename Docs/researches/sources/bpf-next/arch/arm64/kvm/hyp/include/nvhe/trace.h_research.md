# Research: sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/trace.h

Source group: `group-000736-c545959091e0`
Grouped report: `Docs/researches/groups/group-000736-c545959091e0_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp/include/nvhe/trace.h`
- Purpose: nVHE remote tracing API and event-emission macro layer.
- Important symbols/config:
  `__tracing_get_vcpu_pid()`, `HYP_EVENT(...)` macro expansion for enabled builds, `tracing_reserve_entry()`, `tracing_commit_entry()`, `__tracing_*` control APIs.
- Dependencies/integration:
  builds on remote-event infrastructure and `asm/kvm_hyptrace.h`; event enable state comes from generated event-id objects.
- Risks:
  tracing paths must tolerate being called from EL2; disabled-build stubs return `-ENODEV` or no-op cleanly.
- Study notes:
  the enabled macro emits per-event inline writers, so most runtime cost is compiled away when event not enabled.
