# Research: sources/binutils-gdb/gold/icf.h

Source group: `group-000434-50db236f2439`
Grouped report: `Docs/researches/groups/group-000434-50db236f2439_research.md`

## `sources/binutils-gdb/gold/icf.h`
Purpose: public declaration of gold’s ICF subsystem and its shared data structures.

Important symbols/configuration:
- `class Icf` owns all persistent ICF state:
  - `id_section_`: dense index -> `Section_id`
  - `section_id_`: reverse map
  - `kept_section_id_`: union-like representative map for folded sections
  - `fptr_section_id_`: sections whose function pointers are taken
  - `reloc_info_list_`: relocation metadata keyed by section
  - `extra_identity_list_`: external identity regions, mainly for `.eh_frame`
  - `icf_ready_`: completion flag
- Nested typedefs encode relocation metadata shape:
  - `Sections_reachable_info`
  - `Symbol_info`
  - `Addend_info`
  - `Offset_info`
  - `Reloc_addend_size_info`
  - `Reloc_info`
- Public API:
  - `find_identical_sections`
  - `get_folded_section`
  - `unfold_section`
  - `is_section_folded`
  - `section_has_function_pointers` / `set_section_has_function_pointers`
  - `check_section_for_function_pointers`
  - accessors for relocation/identity maps
- `Extra_identity_info` models “borrowed” identity slices from another section.
- Inline `is_section_foldable_candidate` encodes current candidate policy: `.text*`, `.gcc_except_table*`, `.gnu.linkonce.t*`.

Dependencies:
- Uses `Section_id`, `Section_id_hash`, `Relobj`, `Symbol`, `Target`, `parameters->options()`, and gold unordered containers.
- Includes `elfcpp.h`, `symtab.h`, `object.h`; no implementation logic beyond lightweight inline helpers.

Integration role:
- Serves as the contract between ICF logic, relocation collectors (notably `gc_process_relocs`), and the rest of gold’s link pipeline.
- `check_section_for_function_pointers` centralizes the condition under which relocation scanning should record unsafe function-pointer-taking sections during safe ICF.

Risks:
- `Reloc_info` relies on multiple parallel vectors staying index-aligned; correctness depends on disciplined population elsewhere.
- `unfold_section` only resets the specific section’s representative to itself; callers must understand it does not rebuild equivalence classes globally.
- Candidate filtering is purely prefix-based and intentionally narrow.

Study notes:
- Read this header first to understand the data model, then `icf.cc` for the iteration algorithm.
- `extra_identity_list_` is the key extension point for metadata beyond raw function bytes.
