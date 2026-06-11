# Research: sources/elfutils/libdw/dwarf_formref_die.c

Source group: `group-004709-a20ba873e667`
Grouped report: `Docs/researches/groups/group-004709-a20ba873e667_research.md`

## `sources/elfutils/libdw/dwarf_formref_die.c`
- Purpose: resolves reference-form attributes directly to target DIEs, including absolute refs, alt-debug refs, supplementary refs, and signature-based type refs.
- Important symbols: `dwarf_formref_die`.
- Dependencies: `dwarf_getalt`, `dwarf_offdie`, `__libdw_formref`, `Dwarf_Sig8_Hash_find`, `__libdw_intern_next_unit`.
- Integration role: high-level reference resolver used by integrated attribute/type navigation.
- Risks: `DW_FORM_ref_sig8` may trigger full unit scanning if the signature hash is cold; offset interpretation depends on form/version/ref size rules; alt-debuglink absence is a hard failure for alt refs.
- Study notes: for signature refs, result address is synthesized from the matched type unit’s section base plus `subdie_offset`.
