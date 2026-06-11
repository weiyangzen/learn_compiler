# Research: sources/bpf-next/arch/arm64/kvm/hyp_trace.h

Source group: `group-000738-71a774e448f6`
Grouped report: `Docs/researches/groups/group-000738-71a774e448f6_research.md`

## `sources/bpf-next/arch/arm64/kvm/hyp_trace.h`
- Purpose: tiny feature gate for hyp tracing init.
- Important configuration: `kvm_hyp_trace_init()` is declared only under `CONFIG_NVHE_EL2_TRACING`, otherwise inlined to a no-op returning 0.
- Integration role: lets common init code call tracing setup unconditionally.
- Risks: none locally.
- Study notes: this header documents that the tracing implementation is specifically tied to nVHE EL2 tracing support.
