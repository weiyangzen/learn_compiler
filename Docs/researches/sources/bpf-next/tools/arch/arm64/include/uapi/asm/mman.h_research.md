# Research: sources/bpf-next/tools/arch/arm64/include/uapi/asm/mman.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/arm64/include/uapi/asm/mman.h`
- Purpose: tools-side arm64 mmap header shim for perf.
- Important symbols and deps: includes `uapi/asm-generic/mman.h` and force-defines `MAP_32BIT` as `0` because arm64 does not provide it.
- Integration/risk/study notes: compatibility convenience only; the zero-value fallback means code can compile portably without implying actual `MAP_32BIT` behavior.
