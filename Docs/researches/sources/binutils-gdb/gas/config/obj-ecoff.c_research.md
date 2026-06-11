# Research: sources/binutils-gdb/gas/config/obj-ecoff.c

Source group: `group-000173-8cda1cea4886`
Grouped report: `Docs/researches/groups/group-000173-8cda1cea4886_research.md`

## `sources/binutils-gdb/gas/config/obj-ecoff.c`
- Purpose: ECOFF object-format glue layer; delegates most real work to generic ECOFF support while providing format hooks, section ordering/VMA setup, and pseudo-op registration.
- Important symbols/configuration: `ecoff_frob_file_before_fix`, `ecoff_frob_file`, `obj_ecoff_set_ext`, `obj_pseudo_table`, and `ecoff_format_ops`.
- Dependencies: depends on generic ECOFF support functions/types (`ecoff_build_debug`, `ecoff_frob_symbol`, `ecoff_directive_*`, `bfd_ecoff_set_gp_value`, `bfd_ecoff_set_regmasks`) plus target globals for MIPS/Alpha register masks and GP.
- Integration role: arranges section ordering/VMA policy, register-mask emission, and swapping of ECOFF debug data into BFD’s expected structures.
- Risks/study notes: section ordering is explicitly “magic” for Alpha/MIPS and linker-sensitive. The code removes/reinserts sections in BFD lists, so correctness depends on exact section-name matching. Most debugging directives are delegated, so this file is primarily integration scaffolding.
