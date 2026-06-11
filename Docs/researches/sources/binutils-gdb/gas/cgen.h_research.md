# Research: sources/binutils-gdb/gas/cgen.h

Source group: `group-000171-5f0beacdfb41`
Grouped report: `Docs/researches/groups/group-000171-5f0beacdfb41_research.md`

## `sources/binutils-gdb/gas/cgen.h`
- Public header for the CGEN/GAS bridge, exposing the CPU descriptor, fixup limits, result structures, and API entry points.
- Important definitions: `GAS_CGEN_MAX_FIXUPS`, `finished_insnS`, saved-fixup-chain API, fixup recording APIs, relocation helpers, and the required target hook `md_cgen_lookup_reloc`.
- Dependencies: CGEN types plus GAS core types like `fragS`, `fixS`, `expressionS`, `segT`, `arelent`.
- Integration role: defines the contract target `tc-*` code uses when driven by CGEN-generated instruction descriptions.
- Risks/study notes: this header codifies narrow fixed-size arrays, so ports with unusual fixup counts must override `GAS_CGEN_MAX_FIXUPS`.
