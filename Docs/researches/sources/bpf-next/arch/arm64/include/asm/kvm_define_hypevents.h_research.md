# Research: sources/bpf-next/arch/arm64/include/asm/kvm_define_hypevents.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kvm_define_hypevents.h`
- Purpose: adapts generic remote trace event machinery to arm64 KVM hyp events.
- Key symbols/config: sets `REMOTE_EVENT_INCLUDE_FILE` to `kvm_hypevents.h`, places records in `"_hyp_events"`, and maps `HYP_EVENT(...)` to `REMOTE_EVENT(...)`.
- Integration/risk/study: depends on `trace/define_remote_events.h`; small but important for build-time trace code generation, and section-name consistency matters for discovery by the tracing runtime.
