# Research: sources/binutils-gdb/gas/config/te-hppa64.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/te-hppa64.h`
64-bit PA-RISC environment: `TARGET_ARCH_SIZE 64`, `LABELS_WITHOUT_COLONS 1`, and `obj-format.h`. It extends `te-hppa` behavior with an architecture-width default. The main effect is through generic code consulting target size and colonless-label policy.
