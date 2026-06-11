# Research: sources/binutils-gdb/gas/config/tc-sparc.h

Source group: `group-000200-d8a333fcb3e5`
Grouped report: `Docs/researches/groups/group-000200-d8a333fcb3e5_research.md`

## `sources/binutils-gdb/gas/config/tc-sparc.h`
Purpose: macro/configuration header that plugs SPARC behavior into generic GAS.

Important symbols/configuration: sets `TARGET_ARCH`, `TARGET_MACH`, and `TARGET_FORMAT`; forces `SPARC_BIENDIAN`; marks relocation expansion as possible with `MAX_RELOC_EXPANSION 2`; and redirects alignment handling to `sparc_cons_align`/`sparc_handle_align`. `LISTING_HEADER`, DWARF defaults, and `sparc_cie_data_alignment` integration are also defined here.

Integration role: `tc_fix_adjustable` encodes SPARC PIC/TLS relocation-preservation policy, `tc_adjust_symtab` invokes `sparc_adjust_symtab`, and `elf_tc_final_processing`/`md_finish` route final ELF/object-attribute work to `tc-sparc.c`. `TC_PARSE_CONS_EXPRESSION` and `TC_CONS_FIX_NEW` install SPARC-specific `%r_*` constant parsing and reloc creation. `TC_FIX_DATA_*` reserves `tc_fix_data` for secondary addends such as `R_SPARC_OLO10`.

Risks: this header contains several policy macros that must remain synchronized with implementation logic in `tc_gen_reloc` and `md_apply_fix`, especially `tc_fix_adjustable` and the cons/fixup hooks. `md_convert_frag` and `md_estimate_size_before_relax` are intentionally fatal, so SPARC relies on custom behavior rather than generic relaxation hooks.

Study notes: use this file as the contract index for `tc-sparc.c`. The most consequential pieces are the PIC-adjustability rules, cons parsing hooks, and DWARF/CFI integration points.
