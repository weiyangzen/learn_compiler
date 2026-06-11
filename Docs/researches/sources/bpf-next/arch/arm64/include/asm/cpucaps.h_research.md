# Research: sources/bpf-next/arch/arm64/include/asm/cpucaps.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/cpucaps.h`
Purpose: compile-time filter for whether a CPU capability can ever exist in this build. Key symbols: `cpucap_is_possible()` switching on `ARM64_*` caps and `CONFIG_*` options. Depends on `cpucap-defs.h` and config symbols; integrates as a fast guard before runtime capability checks. Risks/study: callers must pass a compile-time constant, enforced by `compiletime_assert`.
