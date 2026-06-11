# Research: sources/bpf-next/arch/arm64/include/asm/string.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/string.h`
Purpose: arch string/memory routine declarations and sanitizer-specific remapping. It advertises optimized implementations for string/mem primitives, with KASAN-dependent macro replacement to non-instrumented `__mem*` functions and `__NO_FORTIFY` suppression. Risk: instrumented vs non-instrumented builds can silently change which implementation a caller gets.
