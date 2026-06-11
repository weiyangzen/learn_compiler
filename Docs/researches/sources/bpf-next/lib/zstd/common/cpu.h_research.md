# Research: sources/bpf-next/lib/zstd/common/cpu.h

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zstd/common/cpu.h`
- x86 CPU feature detection helpers modeled after Folly, implemented with inline `cpuid`.
- Key symbols are `ZSTD_cpuid_t`, `ZSTD_cpuid()`, and the generated `ZSTD_cpuid_*()` feature predicates for SSE/AVX/BMI/etc.; it depends on `mem.h`.
- Risk/study note: this is architecture-specific and only meaningful on x86-family builds; the PIC-safe 32-bit GCC path is the nontrivial part to inspect.
