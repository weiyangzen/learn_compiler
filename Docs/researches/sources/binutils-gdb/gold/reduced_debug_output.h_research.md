# Research: sources/binutils-gdb/gold/reduced_debug_output.h

Source group: `group-000441-913097914167`
Grouped report: `Docs/researches/groups/group-000441-913097914167_research.md`

## `sources/binutils-gdb/gold/reduced_debug_output.h`

Purpose: declares output-section subclasses for reduced `.debug_abbrev` and `.debug_info` emission.

Important symbols/configuration:
- `Output_reduced_debug_abbrev_section`:
  - `data_`: rebuilt abbrev payload.
  - `abbrev_mapping_`: old `(offset, number)` to new `(number, data index)` mapping.
  - `sized_`, `abbrev_count_`, `failed_`.
  - `set_requires_postprocessing()` in constructor.
- `Output_reduced_debug_info_section`:
  - `associated_abbrev_`: required backpointer to the reduced abbrev section.
  - `data_`, `failed_`.
  - `set_abbreviations(...)`, `get_die_end(...)`.

Dependencies:
- `output.h` for `Output_section`.
- STL `map`, `pair`, `vector`.

Integration role:
- Encapsulates debug-size reduction as section-specific postprocessing, fitting into gold’s general “write raw, then finalize buffer” output pipeline.

Risks:
- `associated_abbrev_` is not initialized in the constructor; callers must set it before final sizing/writing.
- Failure is tracked per-section and handled by warnings plus raw-buffer passthrough, so callers must not assume reduction occurred.

Study notes:
- The header makes the architecture clear: abbrev reduction must happen before info reduction can remap abbreviation numbers.
- Both classes are stateful one-shot transformers over postprocessing buffers.
