# Research: sources/binutils-gdb/gas/config/te-pc532mach.h

Source group: `group-000206-b8428cad499d`
Grouped report: `Docs/researches/groups/group-000206-b8428cad499d_research.md`

## `sources/binutils-gdb/gas/config/te-pc532mach.h`
Mach/pc532 ns32k environment: hardwires `TARGET_FORMAT "a.out-pc532-mach"` and defines `NS32532` and `NS32381`. It parallels `te-nbsd532.h` for a different OS target. The main study point is how these fixed format/ISA macros steer ns32k backend behavior.
