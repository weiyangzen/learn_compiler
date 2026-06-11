# Research: sources/bpf-next/arch/x86/boot/cpuflags.h

Source group: `group-000901-0bb49b419a31`
Grouped report: `Docs/researches/groups/group-000901-0bb49b419a31_research.md`

## `sources/bpf-next/arch/x86/boot/cpuflags.h`
Declares the compact early-boot CPU feature model (`struct cpu_features`), globals, and helpers like `get_cpuflags()`/`cpuid_count()`, with `has_eflag()` stubbed true on 64-bit builds. Its role is to define the ABI between boot CPU probing and validation logic.
