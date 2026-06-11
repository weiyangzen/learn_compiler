# Research: sources/bpf-next/arch/x86/lib/cpu.c

Source group: `group-000946-0ab96f77daf1`
Grouped report: `Docs/researches/groups/group-000946-0ab96f77daf1_research.md`

## `sources/bpf-next/arch/x86/lib/cpu.c`
Small utility file decoding CPUID signature fields into family, model, and stepping. `x86_family()` applies extended-family logic for family `0xf`; `x86_model()` composes base and extended model when family is at least `0x6`; `x86_stepping()` extracts low nibble. Exported GPL symbols indicate cross-subsystem reuse. Risk is low; this is straightforward architectural bitfield decoding.
