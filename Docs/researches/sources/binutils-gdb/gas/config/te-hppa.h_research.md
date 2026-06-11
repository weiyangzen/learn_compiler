# Research: sources/binutils-gdb/gas/config/te-hppa.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/te-hppa.h`
PA-RISC environment config: `LABELS_WITHOUT_COLONS 1` plus `obj-format.h`. The significant behavior is syntax-related: suffix-like labels need not end with `:`. Risk is parser ambiguity, not encoding logic.
