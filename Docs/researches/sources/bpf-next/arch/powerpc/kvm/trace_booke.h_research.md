# Research: sources/bpf-next/arch/powerpc/kvm/trace_booke.h

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/kvm/trace_booke.h`
BookE-specific tracepoint header defining exit, TLB, ref-release, and queued-IRQ-priority events. Important items are `kvm_exit`, `kvm_booke206_stlb_write`, `kvm_booke206_gtlb_write`, `kvm_booke206_ref_release`, and `kvm_booke_queue_irqprio`, with conditional symbol tables for SPE and e500mc priorities. Integration is with BookE MMU/interrupt paths; risks are mostly trace ABI stability and conditional event content varying with config.
