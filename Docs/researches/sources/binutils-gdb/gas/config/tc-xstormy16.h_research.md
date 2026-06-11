# Research: sources/binutils-gdb/gas/config/tc-xstormy16.h

Source group: `group-000205-9ba9d775ff0c`
Grouped report: `Docs/researches/groups/group-000205-9ba9d775ff0c_research.md`

## `sources/binutils-gdb/gas/config/tc-xstormy16.h`

- Purpose: target configuration header for XSTORMY16, binding GAS to the CGEN-based backend and defining object/debug/fixup policies.
- Important symbols/config:
  - `TC_XSTORMY16`, fixed target identity `bfd_arch_xstormy16`, `"elf32-xstormy16"`, little-endian (`TARGET_BYTES_BIG_ENDIAN 0`).
  - Enables local labels and diff expressions (`LOCAL_LABELS_FB`, `DIFF_EXPR_OK`), normal `.word` handling, and states `MD_APPLY_SYM_VALUE 0`.
  - Redirects core hooks:
    - `md_apply_fix -> xstormy16_md_apply_fix`
    - `tc_fix_adjustable -> xstormy16_fix_adjustable`
    - `TC_FORCE_RELOCATION -> xstormy16_force_relocation`
    - `tc_gen_reloc -> gas_cgen_tc_gen_reloc`
    - `MD_PCREL_FROM_SECTION -> md_pcrel_from_section`
    - `TC_CONS_FIX_NEW -> xstormy16_cons_fix_new`
    - `md_cgen_record_fixup_exp -> xstormy16_cgen_record_fixup_exp`
  - DWARF min instruction length is `2`.
  - `TC_FX_SIZE_SLACK(FIX) 2` documents that this target over-allocates fixup size.
- Dependencies/integration role:
  - This header is the bridge between GAS generic code and the CGEN/custom routines in `tc-xstormy16.c`.
  - It explicitly opts into `TC_HANDLES_FX_DONE`, so the backend owns more of the fixup lifecycle.
- Risks:
  - `TC_FX_SIZE_SLACK` is a visible workaround for backend sizing issues; it suggests historical fragility in encoded-fixup sizing.
  - Because reloc generation is delegated to generic CGEN code while fix application is overridden, correctness depends on those two paths staying consistent.
- Study notes: read this file alongside `tc-xstormy16.c` to see where the target uses generic CGEN behavior unchanged and where it substitutes custom hooks.
