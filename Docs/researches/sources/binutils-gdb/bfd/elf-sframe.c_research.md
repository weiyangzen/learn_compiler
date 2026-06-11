# Research: sources/binutils-gdb/bfd/elf-sframe.c

Source group: `group-000099-759c221aec65`
Grouped report: `Docs/researches/groups/group-000099-759c221aec65_research.md`

## `sources/binutils-gdb/bfd/elf-sframe.c`
- Purpose: parse, track, merge, relocate, and emit `.sframe` sections during ELF linking.
- Important symbols/config: section-private state lives in `struct sframe_dec_info` / `struct sframe_enc_info` attached via `sec->sec_info`; helper accessors track per-function deletion and relocation metadata; `_bfd_elf_parse_sframe`, `_bfd_elf_merge_section_sframe`, `_bfd_elf_sframe_section_offset`, and `_bfd_elf_write_section_sframe` are the core stages.
- Dependencies/integration: depends on `sframe-api.h` and `sframe-internal.h`; integrates with generic ELF relocation cookies, section-discard logic, linker-created sections, and final section writing. Output state is stored on `elf_link_hash_table->sfe_info`.
- Risks: many assumptions are enforced with `BFD_ASSERT`, especially around relocation layout and function/FDE correspondence; `sframe_read_value` hardcodes 8-byte signed reads and even comments `FIXME endianness ??`; failures often mark the section `SEC_EXCLUDE`, so bad input silently drops unwind data after diagnostics.
- Study notes: this code distinguishes decoder-time per-input state from encoder-time merged output state; relocation handling is unusual because function-start fields are kept PC-relative inside SFrame records, and `_bfd_elf_sframe_section_offset` compensates for generic ELF relocation offset adjustment.
