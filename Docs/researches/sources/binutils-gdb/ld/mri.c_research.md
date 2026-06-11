# Research: sources/binutils-gdb/ld/mri.c

Source group: `group-000496-d8107d8f61b5`
Grouped report: `Docs/researches/groups/group-000496-d8107d8f61b5_research.md`

## `sources/binutils-gdb/ld/mri.c`
- Purpose: builds linker-script statements from MRI-style linker script commands.
- Important symbols: linked lists of `section_name_struct` hold MRI directives for ordering, aliasing, address assignment, “only load”, alignment, and subalignment. `mri_draw_tree()` converts accumulated MRI directives into normal `lang_*` output-section/wildcard statements exactly once.
- Dependencies: expression builder (`etree_type`, `exp_nameop`, `exp_assign`, `exp_intop`), `lang_*` script AST API, wildcard structures, libiberty allocation helpers.
- Integration role: compatibility layer translating MRI syntax into the standard linker-script internal representation, plus direct effects like `mri_load()` adding input files and `mri_name()`/`mri_format()` setting output properties.
- Notable behavior: duplicate section directives replace older ones via `lookup()`. `mri_draw_tree()` merges address directives into order, honors `only_load`, synthesizes wildcard selectors, and maps aliases to the same output section. `mri_format()` only recognizes `"S"` -> `"srec"`.
- Risks/study notes: state is mostly static globals (`base`, `order`, `done_tree`), so this is not reentrant. `symbol_truncate` is settable but not used in the visible code, suggesting behavior depends on unseen parser/use sites. `done_tree` means later MRI directives after tree emission would be ignored.
