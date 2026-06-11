# Research: sources/bpf-next/arch/arm64/include/asm/kvm_hyptrace.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/kvm_hyptrace.h`
- Purpose: metadata definitions for KVM hyp tracing buffers and event-ID tables.
- Key symbols/config: `struct hyp_trace_desc` wraps backing pages plus a `trace_buffer_desc`; `struct hyp_event_id` pairs a short ID with an `enabled` atomic; linker ranges `__hyp_events_*` and `__hyp_event_ids_*` expose discoverable sections.
- Integration/risk/study: depends on `linux/ring_buffer.h`; this is binary-layout-sensitive tracing metadata, so section placement and struct packing matter.
