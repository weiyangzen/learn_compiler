# Research: sources/binutils-gdb/gdb/features/loongarch/base32.c

Source group: `group-000304-4de2a290cec8`
Grouped report: `Docs/researches/groups/group-000304-4de2a290cec8_research.md`

## `sources/binutils-gdb/gdb/features/loongarch/base32.c`
Generated constructor `create_feature_loongarch_base32` builds the LoongArch base feature imperatively with `tdesc_create_feature`/`tdesc_create_reg`. Important details are sequential `regnum` assignment, pointer-typed registers (`r1`, `pc`, `badv` as code/data pointers), and inclusion of `orig_a0` for syscall-state exposure. It depends on `gdbsupport/tdesc.h` and is meant to be composed by a larger target-description builder; risk is reg-order drift if XML and generated C ever diverge, so edits should happen in `base32.xml`.
