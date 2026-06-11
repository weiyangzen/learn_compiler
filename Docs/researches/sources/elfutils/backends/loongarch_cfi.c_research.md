# Research: sources/elfutils/backends/loongarch_cfi.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/loongarch_cfi.c`
Purpose: encodes default DWARF CFI assumptions for LoongArch. Important symbols: `loongarch_abi_cfi`, static `abi_cfi`, `data_alignment_factor = -4`, `return_address_register = 1`; dependencies are DWARF CFA opcodes and `ULEB128_7` encoding macros. Integration role: supplies unwinder defaults for CFA, SP, RA, callee-saved integer/FP registers; risk/study note: the hardcoded data-alignment factor and saved-register set are ABI assumptions that must stay aligned with the LoongArch ELF ABI.
