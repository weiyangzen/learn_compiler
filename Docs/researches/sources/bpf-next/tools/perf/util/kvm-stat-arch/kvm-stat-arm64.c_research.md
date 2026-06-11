# Research: sources/bpf-next/tools/perf/util/kvm-stat-arch/kvm-stat-arm64.c

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/kvm-stat-arch/kvm-stat-arm64.c`
ARM64 KVM stat backend. It defines exit-reason tables from `arm64_exception_types.h`, identifies relevant tracepoints (`kvm_entry`, `kvm_exit`), and overrides decode for `ARM_EXCEPTION_TRAP` so `esr_ec` is used with a second table of exception classes. Dependencies are perf `evsel` field extraction and generic KVM stat ops/decoders. Integration role is to provide ISA-specific `kvm_events_ops` and registration hooks queried by generic `kvm-stat.c`. Risk is small but important: correct field names (`ret`, `esr_ec`) and the trap special-case are what make ARM64 output meaningful.
