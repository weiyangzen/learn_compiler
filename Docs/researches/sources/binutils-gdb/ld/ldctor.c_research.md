# Research: sources/binutils-gdb/ld/ldctor.c

Source group: `group-000495-acfe2d456b92`
Grouped report: `Docs/researches/groups/group-000495-acfe2d456b92_research.md`

## `sources/binutils-gdb/ld/ldctor.c`
- Purpose: implements linker-side constructor/set aggregation for the `CONSTRUCTORS` script command and legacy set-building behavior.
- Important symbols: globals `constructor_list`, `constructors_sorted`, `sets`; `ldctor_add_set_entry` records set members during early link; `ldctor_build_sets` materializes linker statements that emit count, elements, and trailing zero for each set; `ctor_prio` / `ctor_cmp` implement g++ constructor priority sorting.
- Dependencies: uses linker expression builders (`exp_assign`, `exp_unop`, `exp_intop`, `exp_relop`), language-layer statement emitters (`lang_add_assignment`, `lang_add_data`, `lang_add_reloc`), BFD reloc metadata (`bfd_reloc_type_lookup`, `bfd_get_reloc_size`), and map output helpers (`minfo`, `print_spaces`).
- Integration role: bridges collected symbol/set metadata into synthetic linker-script statements before final allocation/link phases; marks contributing sections `SEC_KEEP` so `--gc-sections` does not discard referenced constructor payloads.
- Risks: rejects mixed reloc kinds or mixed object formats within one set; nonrelocatable and relocatable links take different paths, so reloc-size/howto lookup failures can silently skip set emission after diagnostics; sorting is only enabled once globally and assumes one `CONSTRUCTORS` command.
- Study notes: emitted layout is “count, elements..., 0” using a size chosen from reloc width (`BYTE/SHORT/LONG/QUAD/SQUAD`); stable sorting is preserved by storing original element indices.
