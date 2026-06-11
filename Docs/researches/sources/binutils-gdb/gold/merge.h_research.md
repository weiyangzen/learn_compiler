# Research: sources/binutils-gdb/gold/merge.h

Source group: `group-000437-d41193304330`
Grouped report: `Docs/researches/groups/group-000437-d41193304330_research.md`

## `sources/binutils-gdb/gold/merge.h`

Purpose: declarations for merge-section infrastructure: per-object merge maps, shared merge-output base class, fixed-size merge outputs, and typed string-merge outputs.

- Important symbols/configuration:
  - `Object_merge_map`:
    - `add_mapping`, `get_output_offset`, `find_merge_section`, `initialize_input_to_output_map<size>`.
    - `Input_merge_entry` and `Input_merge_map` define the stored mapping model.
    - `output_data` pointer inside `Input_merge_map` disambiguates multiple merged datasets feeding the same output section.
  - `Output_merge_base : Output_section_data`:
    - Stores `entsize`, `keeps_input_sections_`, `first_relobj_`, `first_shndx_`, and `input_sections_`.
    - Exposes `is_string`, `keeps_input_sections`, `set_keeps_input_sections`, and script-processing accessors.
  - `Output_merge_data`:
    - Raw byte buffer (`p_`, `len_`, `alc_`), `input_count_`, and a dedup hash table.
    - Overrides for add/finalize/write/mapfile/stats behavior.
  - `Output_merge_string<Char_type>`:
    - `Stringpool_template<Char_type> stringpool_`, per-input merged-string bookkeeping, input counters.
    - Finalization and output methods specialized by character type.
- Dependencies:
  - Includes `stringpool.h` and `output.h`; depends on types like `Relobj`, `Section_id`, `Mapfile`, `Output_file`, and ELF-sized address helpers.
  - The inheritance from `Output_section_data` places merge outputs directly in the linker’s synthetic output-data hierarchy.
- Integration role:
  - Defines the abstraction boundary that lets other linker code treat merged data as output-section data while still asking for input-to-output offset translations.
  - Script-processing support is built in through retained input-section metadata when enabled.
- Risks:
  - Comments describe subtle invariants: a single input section may map to different merged datasets within one output section, so `output_data` identity matters for correctness.
  - `set_keeps_input_sections()` asserts no input has been consumed yet in derived classes; calling it too late is a hard invariant violation.
  - `first_shndx()` comment says “valid only if merge section is not valid”, likely a typo for “not empty”; readers should trust the assertion, not the wording.
- Study notes:
  - This header is the conceptual map for SHF_MERGE handling in `gold`.
  - Focus on three layers:
    1. `Object_merge_map` for relocation/address translation.
    2. `Output_merge_base` for common merged-output behavior.
    3. `Output_merge_data` vs `Output_merge_string` for the two merge strategies.
