# Research: sources/bpf-next/arch/x86/include/asm/perf_event_p4.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/perf_event_p4.h`
Specialized performance-event definitions for NetBurst/P4: ESCR/CCCR bitfields, event/opcode enums, event-mask enumerations, packed config format, HT-aware defaults, and PEBS metric encoding. Depends on CPU topology globals like `__max_threads_per_core` and generic bitops. Integration role: legacy PMU support with non-architectural register programming. Risk: config packing is overloaded with software-reserved bits; the comments are effectively the ABI documentation and must stay in sync with writer code.
