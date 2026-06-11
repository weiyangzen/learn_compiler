# Research: sources/bpf-next/arch/x86/include/asm/perf_event.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/perf_event.h`
Defines x86 PMU architectural constants, CPUID decode unions, PEBS/LBR/IBS record layouts, fixed-counter pseudo-encodings, guest PMU hooks, and perf-facing helper declarations. Depends on Intel/AMD config splits, local APIC, perf events, static calls, and user-copy NMI helpers. Integration role: shared contract between x86 perf core and PMU-specific implementations. Risk/study note: many numeric encodings map directly to MSR ABI; pseudo-events like Topdown/fixed counters are software conventions layered on hardware.
