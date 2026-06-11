# Research: sources/bpf-next/arch/x86/include/asm/string_64.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/string_64.h`
- 64-bit arch string/memory declarations with inline `memset16/32/64` and optional `memcpy_flushcache()`.
- Integration is core primitive selection for x86-64, with KMSAN and flushcache-specific branches. Risk: behavior changes under sanitizer configs, and `memcpy_flushcache()` uses non-temporal instructions for certain constant sizes.
