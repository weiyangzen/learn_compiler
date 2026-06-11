# Research: sources/binutils-gdb/gdbserver/xtensa-xtregs.cc

Source group: `group-000412-d63a59dc0357`
Grouped report: `Docs/researches/groups/group-000412-d63a59dc0357_research.md`

## `sources/binutils-gdb/gdbserver/xtensa-xtregs.cc`
- Purpose: static table mapping Xtensa extended register metadata between kernel ptrace layout and GDB register cache layout.
- Important symbols: `xtensa_regtable_t`, `XTENSA_ELF_XTREG_SIZE`, and `xtensa_regmap_table`.
- Dependencies: none visible beyond built-in C types.
- Integration role: data-only ABI description for Xtensa register transfer code elsewhere.
- Risks/study notes: this is ABI-sensitive table data; field values like offsets, sizes, coprocessor IDs, and `dbnum` must stay aligned with kernel/user ABI. The visible table currently contains only one real entry plus a `{ 0 }` sentinel.
