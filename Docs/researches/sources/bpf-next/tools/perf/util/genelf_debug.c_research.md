# Research: sources/bpf-next/tools/perf/util/genelf_debug.c

Source group: `group-004552-3822d00cc400`
Grouped report: `Docs/researches/groups/group-004552-3822d00cc400_research.md`

## `sources/bpf-next/tools/perf/util/genelf_debug.c`
- Purpose: emits DWARF `.debug_line`, `.debug_info`, and `.debug_abbrev` sections for JITed code from jitdump debug entries.
- Important symbols/config:
  - `buffer_ext` dynamic byte-buffer helper with doubling growth.
  - DWARF header structs: `debug_line_header`, `compilation_unit_header`.
  - LEB128 emitters and opcode builders (`emit_*` helpers).
  - `emit_lineno_info()` encodes the DWARF line-state machine from `debug_entry` records.
  - `jit_process_debug_info()` normalizes addresses relative to `code_addr`.
  - `jit_add_debug_info()` appends debug sections to an existing ELF.
- Dependencies: libelf, DWARF constants, jitdump `debug_entry` layout, Linux `zalloc`.
- Integration role: optional debug augmentation path used by `jit_write_elf()` when richer source correlation is available.
- Risks:
  - DWARF generation is hand-rolled and only targets a narrow DWARF2/32-bit CU-header model.
  - `jit_process_debug_info()` mutates input debug entries in place by subtracting `code_addr`.
  - Buffer code uses raw pointer arithmetic on `void *`, relying on GNU C extensions.
- Study notes:
  - Best understood as a serializer for a constrained jitdump-to-DWARF mapping, not a general DWARF library.
  - The “repeated filename marker” handling is a perf/jitdump-specific optimization.
