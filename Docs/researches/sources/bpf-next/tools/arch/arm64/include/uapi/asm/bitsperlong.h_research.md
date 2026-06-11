# Research: sources/bpf-next/tools/arch/arm64/include/uapi/asm/bitsperlong.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/arm64/include/uapi/asm/bitsperlong.h`
- Purpose: fixes arm64 userspace word size for tools headers by setting `__BITS_PER_LONG` to `64`.
- Important symbols and deps: only `__BITS_PER_LONG`, then inclusion of `asm-generic/bitsperlong.h`.
- Integration/risk/study notes: trivial ABI shim; any divergence would corrupt structure/layout assumptions in imported UAPI code.
