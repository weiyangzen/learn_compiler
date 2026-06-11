# Research: sources/bpf-next/arch/arm64/include/asm/sections.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/sections.h`
Purpose: arm64-specific linker section markers. It exposes numerous text/data boundaries for alternatives, idmap/hyp text, trampolines, hibernate code, init/exit text, and provides `entry_tramp_text_size()`. Integration: used by patching, unwind, KVM/hyp, and memory-protection setup.
