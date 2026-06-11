# Research: sources/binutils-gdb/bfd/binary.c

Source group: `group-000088-c1705499372f`
Grouped report: `Docs/researches/groups/group-000088-c1705499372f_research.md`

## `sources/binutils-gdb/bfd/binary.c`
- Purpose: minimal BFD backend for raw binary files, mainly for treating arbitrary bytes as one `.data` section and for writing flat binary output.
- Important symbols/configuration: `BIN_SYMS` fixed at 3; global `bfd_binary_symbol_prefix`; backend entry points `binary_object_p`, `binary_get_section_contents`, `binary_get_symtab_upper_bound`, `binary_canonicalize_symtab`, `binary_set_section_contents`; target vector `binary_vec`.
- Dependencies: generic BFD section/symbol helpers, `_bfd_generic_*` fallbacks, `safe-ctype` for symbol-name mangling.
- Integration role: gives objcopy and related tools a backend that bypasses structured object metadata. On input it synthesizes `.data` plus `_binary_*_{start,end,size}`-style symbols; on output it maps section LMAs directly to file offsets.
- Risks: accepts any file as binary when target is explicitly selected, so format detection is intentionally weak; sparse LMAs can produce huge or negative file offsets and only trigger warnings; symbol names are filename-derived and sanitized by replacing non-alnum chars with `_`, which can collide.
- Study notes: this backend is intentionally thin. Focus on the special meaning of start address/LMA for flat output and on the three synthetic symbols, since tooling often relies on them.
