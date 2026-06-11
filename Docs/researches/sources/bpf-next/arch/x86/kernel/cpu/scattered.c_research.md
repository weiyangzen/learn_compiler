# Research: sources/bpf-next/arch/x86/kernel/cpu/scattered.c

Source group: `group-000927-3e6c7456e045`
Grouped report: `Docs/researches/groups/group-000927-3e6c7456e045_research.md`

## `sources/bpf-next/arch/x86/kernel/cpu/scattered.c`
- Purpose: table-driven discovery of x86 feature bits that live in nonstandard CPUID leaves/subleaves.
- Important symbols: `struct cpuid_bit`, sorted `cpuid_bits[]`, `init_scattered_cpuid_features()`.
- Dependencies/integration: populates `cpuinfo_x86` capability bits by issuing `cpuid_count()` only for valid leaves; covers resctrl, SGX, AMD perf, topology, and other scattered features.
- Risks/study notes: table ordering by `level` is part of the contract; duplicated logical features like `X86_FEATURE_MBA` intentionally have vendor-specific entries; all later code using those caps depends on this table being correct.
