# Research: sources/binutils-gdb/opcodes/s390-mkopc.c

Source group: `group-000576-c7ffd278b61e`
Grouped report: `Docs/researches/groups/group-000576-c7ffd278b61e_research.md`

## `sources/binutils-gdb/opcodes/s390-mkopc.c`
- Purpose: build-time generator for the S/390 opcode table. It reads opcode descriptions from `stdin`, expands conditional mnemonic aliases, sorts entries, and emits C source for `s390-opc.tab`.
- Important symbols: `struct op_struct`; `createTable`; `insertOpcode`; `insertExpandedMnemonic`; `s390_cond_extensions`/`s390_crb_extensions`; `dumpTable`; `main`.
- Dependencies: `opcode/s390.h` for CPU, mode, and flag constants. The program assumes a strict textual input format and emits C directly with `printf`.
- Integration role: this is the source-generation step behind the `#include "s390-opc.tab"` in `s390-opc.c`. Its sort order determines how the runtime disassembler finds the “best” opcode match.
- Risks: fixed-size buffers and manual `sscanf` parsing make the generator input-format-sensitive; `malloc`/`realloc` results are not checked; the generator mutates opcode strings in place during expansion/output; malformed mnemonic tag handling is custom and easy to break if the source format changes.
- Study notes: conditional mnemonic expansion is driven by `*` and `$` tags inside mnemonic names, replacing an opcode-mask nibble and appending description suffixes before insertion.
