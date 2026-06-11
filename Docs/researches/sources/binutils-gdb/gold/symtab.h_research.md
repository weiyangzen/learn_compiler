# Research: sources/binutils-gdb/gold/symtab.h

Source group: `group-000445-e7091aae96ad`
Grouped report: `Docs/researches/groups/group-000445-e7091aae96ad_research.md`

## `sources/binutils-gdb/gold/symtab.h`
- Purpose: declares the linker’s symbol model and symbol table API. This is the structural contract for symbol ingestion, resolution, common allocation, warning/ODR tracking, final-value computation, and ELF emission.
- `Symbol` is intentionally compact and non-virtual. It uses a `Source` enum plus unions (`u1_`, `u2_`) and many bitfields instead of polymorphism, trading readability for memory density because the linker may hold very large symbol sets.
- Important API surface: symbol classification (`is_defined`, `is_undefined`, `is_common`, `is_absolute`, `is_preemptible`, `needs_plt_entry`, `needs_dynamic_reloc`, `use_plt_offset`, `can_use_relative_reloc`), table lookup/resolution (`lookup`, `resolve_forwards`, `get_sized_symbol`), definition helpers (`define_in_output_data`, `define_in_output_segment`, `define_as_constant`), and finalization/output (`set_dynsym_indexes`, `finalize`, `write_globals`, `write_section_symbol`).
- `Sized_symbol<size>` carries ELF-size-dependent state (`value_`, `symsize_`) and size-specific init/override helpers. The split between `Symbol` and `Sized_symbol` keeps 32-bit builds smaller while preserving type-safe ELF-width handling.
- Integration role: depends on `elfcpp`, `parameters`, `stringpool`, `object`, plus forward declarations for layout/output/versioning/GC/ICF machinery. It is a central header for relocation handling (`target-reloc.h`) and target logic (`target.cc`).
- Additional subsystems exposed here: `Define_symbol_in_section` and `Define_symbol_in_segment` encode linker-defined symbol recipes; `Symbol_location` and `Symbol_location_hash` support ODR detection; `Warnings` models GNU `.gnu.warning.SYM` behavior.
- Study notes: several methods are only declared here and implemented elsewhere or outside the visible snippet, including symbol override/resolution helpers (`should_override`, `override`, `should_override_with_special`, `override_with_special`), common allocation internals, and cloning details. For behavior, this header needs to be read together with `symtab.cc`.
- Risks: heavy use of raw pointers into `Stringpool`, pointer-keyed unordered maps, unions, and bitfields means invariants matter more than type-system protection. Mis-setting `source_` or one of the visibility/locality flags can cascade into wrong relocation, PLT/GOT, or exported-symbol decisions.
