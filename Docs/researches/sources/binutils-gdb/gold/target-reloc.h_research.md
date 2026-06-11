# Research: sources/binutils-gdb/gold/target-reloc.h

Source group: `group-000445-e7091aae96ad`
Grouped report: `Docs/researches/groups/group-000445-e7091aae96ad_research.md`

## `sources/binutils-gdb/gold/target-reloc.h`
- Purpose: generic relocation scanning and relocation-application framework parameterized by target-specific policy classes. It factors out the common linker logic so targets only provide local/global scan hooks and relocation executors.
- Core templates: `scan_relocs` performs target-independent relocation scanning; `relocate_section` applies relocations and handles discarded COMDAT/debug-section cases; `apply_relocation` builds a synthetic `Rela` and applies it incrementally. These all depend on a `Classify_reloc` helper that abstracts `r_sym`, `r_type`, addends, and relocation record sizes.
- Important support types: `Comdat_behavior` plus `Default_comdat_behavior` choose whether discarded-section relocations are remapped, ignored, or reported; `visibility_error`, `issue_undefined_symbol_error`, and `issue_discarded_error` centralize relocation-time diagnostics.
- Relocatable-link support: `Default_classify_reloc`, `Default_scan_relocatable_relocs`, `Default_emit_relocs_strategy`, `scan_relocatable_relocs`, and `relocate_relocs` handle `-r`/`--emit-relocs` cases, including rewriting symbol indexes and addends when a relocation is converted to reference an output-section symbol.
- Integration role: depends directly on `symtab.h`, `object.h`, `reloc.h`, and `reloc-types.h`, and expects `Relocate_info`, `Relocatable_relocs`, `Output_section`, `Sized_relobj_file`, and `Target` APIs to be available. It is the generic relocation engine used by target backends.
- Study notes: local/global symbol handling is intentionally asymmetric. Locals often use `Symbol_value<size>` directly from the object, while globals pass through `Symbol_table` forwarder resolution and final-value state, including TLS/IFUNC tagging.
- Risks: many correctness decisions are template-policy-driven rather than type-enforced. A target that misclassifies relocation size/addend layout or COMDAT behavior can silently corrupt output. Discarded-section remapping is explicitly incomplete for globals in the `CB_PRETEND` path.
