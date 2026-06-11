# Research: sources/bpf-next/tools/perf/util/kvm-stat-arch/kvm-stat-s390.c

Source group: `group-004555-805eeb81e261`
Grouped report: `Docs/researches/groups/group-004555-805eeb81e261_research.md`

## `sources/bpf-next/tools/perf/util/kvm-stat-arch/kvm-stat-s390.c`
s390 KVM stat backend. It defines the main SIE intercept table plus child-event tables for intercepted instructions, SIGP, DIAG, and program interrupts, then attaches those child decoders to the generic exit event flow. Dependencies include the s390 SIE uapi header and generic KVM stat helpers. Integration role is richer than the simpler backends because child tracepoints refine a generic exit into subcategories. Risk is mostly semantic: the field names must match tracepoint payloads, and unknown cpuid strings cause `-ENOTSUP`.
