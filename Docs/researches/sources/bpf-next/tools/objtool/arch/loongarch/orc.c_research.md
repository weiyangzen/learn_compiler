# Research: sources/bpf-next/tools/objtool/arch/loongarch/orc.c

Source group: `group-004434-96090825242a`
Grouped report: `Docs/researches/groups/group-004434-96090825242a_research.md`

## `sources/bpf-next/tools/objtool/arch/loongarch/orc.c`
- Purpose: Converts generic CFI state into LoongArch ORC unwind entries and writes them into ELF sections.
- Important symbols: `init_orc_entry()`, `write_orc_entry()`, `orc_print_dump()`, plus local `reg_name()` and `orc_type_name()`.
- Dependencies: ORC enums from `asm/orc_types.h`, generic `struct cfi_state`, `elf_init_reloc_text_sym()`, and warning helpers.
- Integration role: Final backend step for `--orc`, translating CFA/FP/RA provenance into compact runtime unwind metadata.
- Risks: Only `CFI_SP` and `CFI_FP` are accepted as CFA bases, and only `CFI_UNDEFINED`, `CFI_CFA`, `CFI_FP` are accepted for FP/RA bases; unsupported states become hard errors.
- Study notes: Unlike x86, this backend stores both FP and RA recovery information explicitly.
