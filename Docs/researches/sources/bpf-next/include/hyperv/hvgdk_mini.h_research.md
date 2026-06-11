# Research: sources/bpf-next/include/hyperv/hvgdk_mini.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/hyperv/hvgdk_mini.h`
Foundational Hyper-V guest ABI header. It brings in `linux/types.h` and `linux/bits.h`, defines status codes, page constants, x86/arm64 MSR/register namespaces, feature bits, hypercall codes and encoding masks, SynIC/timer/message formats, register names/values, GPA range formats, interrupt/MSI/MMIO/intercept structs, and many architecture-conditional unions. This file is the core dependency for the other Hyper-V headers; its main risks are exact packed-layout requirements, conditional ABI differences between x86 and arm64, and comments that tie constants to external TLFS behavior.
