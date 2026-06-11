# Research: sources/binutils-gdb/gdbsupport/rsp-low.h

Source group: `group-000415-88c5fdb7013b`
Grouped report: `Docs/researches/groups/group-000415-88c5fdb7013b_research.md`

## `sources/binutils-gdb/gdbsupport/rsp-low.h`
Purpose: declarations for low-level RSP helpers.

Key symbols: hex packing/unpacking APIs, string/buffer `bin2hex`, and binary escape/unescape functions.

Dependencies/integration: used by remote protocol code on both GDB and gdbserver sides.

Risks/study notes: `remote_escape_output` is unit-aware (`len_units`, `unit_size`) and may stop before consuming all input if output space cannot fit a whole unit.
