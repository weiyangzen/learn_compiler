# Research: sources/bpf-next/arch/x86/tools/relocs.c

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/tools/relocs.c`
Purpose: core ELF relocation parser/emitter used by both 32-bit and 64-bit `relocs` tools, with special handling for realmode binaries. Important symbols: ELF-generic macros, `struct relocs`, `regex_init()`, `walk_relocs()`, `do_reloc32/64/real`, `emit_relocs()`, `process_*()`. Dependencies: `relocs.h`, ELF class wrappers from `relocs_32.c`/`relocs_64.c`, regex-based symbol classification, little-endian helpers. Integration role: extracts relocation offsets for kernel decompression/relocation and realmode runtime relocation. Risks/study notes: realmode mode distinguishes 16-bit segment relocations vs linear relocations; whitelist regexes are security/correctness sensitive because they suppress fatal absolute-relocation warnings.
