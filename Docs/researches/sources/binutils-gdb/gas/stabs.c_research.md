# Research: sources/binutils-gdb/gas/stabs.c

Source group: `group-000212-04154dd0147c`
Grouped report: `Docs/researches/groups/group-000212-04154dd0147c_research.md`

## `sources/binutils-gdb/gas/stabs.c`
- Purpose: generic STABS directive parsing and assembler-generated STABS debug emission.
- Important symbols: `s_stab_generic`, `get_stab_string_offset`, `aout_process_stab`, `stabs_generate_asm_file`, `stabs_generate_asm_lineno`, `stabs_generate_asm_func`, `stabs_generate_asm_endfunc`.
- Dependencies: subsection management (`subseg_set`, `subseg_new`), symbol creation, ECOFF/a.out stab constants, listing hooks, and the `notes` obstack for temporary names.
- Integration role: supports both explicit `.stab*` directives and auto-generated file/line/function stabs for `-gstabs` assembly.
- Risks: several paths reparse synthetic directive strings instead of building structures directly; memory handling relies on obstack state; debug output shape differs depending on `SEPARATE_STAB_SECTIONS` and object format hooks.
- Study notes: file/line generation uses fake labels and current-function tracking so `N_SLINE` can be function-relative when inside `.func`.
