# Research: sources/binutils-gdb/include/aout/ranlib.h

Source group: `group-000477-8354494aa1e9`
Grouped report: `Docs/researches/groups/group-000477-8354494aa1e9_research.md`

## `sources/binutils-gdb/include/aout/ranlib.h`
Defines the `__.SYMDEF` archive index layout through `struct symdef` plus BSD-compatible aliases like `ranlib`, `ran_strx`, and `ran_off`. It is an archive-format ABI header; the key study note is that field widths use `unsigned long`, reflecting historical format assumptions.
