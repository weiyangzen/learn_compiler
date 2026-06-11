# Research: sources/binutils-gdb/include/opcode/tic6x-control-registers.h

Source group: `group-000489-8fac3c289394`
Grouped report: `Docs/researches/groups/group-000489-8fac3c289394_research.md`

## `sources/binutils-gdb/include/opcode/tic6x-control-registers.h`
- Purpose: pure data-definition fragment for TI C6X control registers using an X-macro pattern. It is intended to be included after defining `CTRL`.
- Important symbols: each `CTRL(...)` row supplies control-register name, ISA variant gate, access mode, register number, and a mask/limit field. Examples include `amr`, `csr`, `tscl`, `irp`, `rep`, `ierr`.
- Dependencies/integration/risks: this file depends entirely on the including context for `CTRL`, `tic6x_ctrl`, ISA variant names, and read/write enum names. The table is concise and reusable, but inclusion-order mistakes or mismatched `CTRL` signatures would fail at compile time in non-obvious ways.
