# Research: sources/bpf-next/drivers/gpu/drm/amd/include/atom-names.h

Source group: `group-001571-40e1fc0c4933`
Grouped report: `Docs/researches/groups/group-001571-40e1fc0c4933_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/atom-names.h`
Purpose: debug-only symbolic name tables for ATOM interpreter opcodes, tables, and IO spaces.

Important symbols/configuration:
- Under `#ifdef ATOM_DEBUG`, defines:
  - `ATOM_OP_NAMES_CNT 123` and `atom_op_names[]`
  - `ATOM_TABLE_NAMES_CNT 74` and `atom_table_names[]`
  - `ATOM_IO_NAMES_CNT 5` and `atom_io_names[]`
- Outside debug builds, only zero-count macros remain; arrays are not emitted.
- Includes `"atom.h"`.

Dependencies:
- Relies on `ATOM_DEBUG` build configuration.
- Depends on opcode/table numbering in external ATOM definitions matching array indices exactly.

Integration role:
- Supports human-readable tracing/logging of ATOM bytecode execution and table dispatch during debugging.
- Avoids shipping the string tables in non-debug builds.

Risks:
- Arrays are mutable `char *`, though they point to string literals; `const char *` would be safer.
- Count macros must stay synchronized with array length and with external enum/opcode spaces.
- No sentinel or compile-time verification is present in this file.

Study notes:
- The contents expose the ATOM interpreter surface area: register/memory ops, control flow, delays, I/O selection, and table calls.
- Table names provide a quick map of firmware-exposed capabilities such as clock, display, GPIO, memory, and encoder control.
