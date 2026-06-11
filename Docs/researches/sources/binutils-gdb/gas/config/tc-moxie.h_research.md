# Research: sources/binutils-gdb/gas/config/tc-moxie.h

Source group: `group-000191-0a32bf8a67ed`
Grouped report: `Docs/researches/groups/group-000191-0a32bf8a67ed_research.md`

## `sources/binutils-gdb/gas/config/tc-moxie.h`
Purpose: compile-time GAS target glue for the Moxie backend.

Important symbols/configuration:
- `TC_MOXIE`, `TARGET_ARCH bfd_arch_moxie`.
- `TARGET_FORMAT`: runtime-selected between `"elf32-bigmoxie"` and `"elf32-littlemoxie"` via `target_big_endian`.
- `TARGET_BYTES_BIG_ENDIAN 1`: default target byte order unless overridden by `-EL`.
- `WORKING_DOT_WORD`: standard `.word` handling.
- `md_estimate_size_before_relax` / `md_convert_frag`: deliberately fatal, meaning this backend does not implement instruction relaxation.
- `md_section_align(SEGMENT, SIZE) (SIZE)`: no backend-specific section alignment changes.

Dependencies:
- Consumed by generic GAS code and paired with implementations in `tc-moxie.c`.

Integration role:
- Declares backend capabilities and hooks so GAS routes assembly, format selection, and section handling through the Moxie implementation.

Risks:
- No relax support; any future variable-length branch optimization would require new hooks rather than incremental changes.
- `TARGET_FORMAT` depends on runtime global state, so option parsing order matters.

Study notes:
- This header is intentionally thin; most target behavior is runtime in `tc-moxie.c`.
