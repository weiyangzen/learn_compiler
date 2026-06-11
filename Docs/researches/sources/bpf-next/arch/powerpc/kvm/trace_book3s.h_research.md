# Research: sources/bpf-next/arch/powerpc/kvm/trace_book3s.h

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/kvm/trace_book3s.h`
Shared symbolic exit-code table for Book3S tracing. It defines `kvm_trace_symbol_exit`, which is consumed by both PR and HV trace headers to stringify trap numbers. Integration role is purely macro-level, but any change here alters trace readability and user-space expectations for symbolic exit names.
