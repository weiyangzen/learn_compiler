# Research: sources/bpf-next/arch/x86/boot/cpucheck.c

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/cpucheck.c`
Core early CPU capability checker that is careful to be buildable in 16/32/64-bit contexts, compares `cpu.flags` against `REQUIRED_MASK*`, and includes vendor/model-specific workarounds for AMD SSE, VIA CX8, Transmeta masked bits, Intel `forcepae`, and the KNL erratum. It depends on `cpuflags.c`, MSR access, command-line parsing, and generated required masks; risk is high because this file is policy-heavy and can change bootability based on subtle vendor quirks.
