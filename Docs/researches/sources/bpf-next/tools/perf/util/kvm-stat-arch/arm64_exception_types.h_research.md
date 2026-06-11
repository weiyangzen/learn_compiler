# Research: sources/bpf-next/tools/perf/util/kvm-stat-arch/arm64_exception_types.h

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/kvm-stat-arch/arm64_exception_types.h`
ARM64-specific constant tables for KVM stat decoding: exception type codes, ESR exception-class codes, and macro-generated symbol lists. It is pure data/configuration, consumed by the ARM64 KVM stat implementation to label exit reasons. Integration role is table-driven decoding rather than logic. Risk is low but correctness depends on staying aligned with kernel/uapi definitions referenced in comments.
