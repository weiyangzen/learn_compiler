# Research: sources/binutils-gdb/gdb/xtensa-xtregs.c

Source group: `group-000404-a8c5d4fcb345`
Grouped report: `Docs/researches/groups/group-000404-a8c5d4fcb345_research.md`

## `sources/binutils-gdb/gdb/xtensa-xtregs.c`
- Purpose: table mapping Linux Xtensa extended-register ptrace layout to GDB register numbers.
- Important symbols: `xtensa_regtable_t`, `XTENSA_ELF_XTREG_SIZE`, and `xtensa_regmap_table` with one visible entry for `scompare1`.
- Dependencies: included directly as source by `xtensa-linux-nat.c`, not as a header.
- Integration role: drives `fetch_xtregs`/`store_xtregs` and the `xtreg_lo`/`xtreg_high` range detection.
- Risks: currently tiny and fully hardcoded; `XTENSA_ELF_XTREG_SIZE` is `4`, so any broader xtregset would require table and size expansion.
