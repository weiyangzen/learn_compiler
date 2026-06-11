# Research: sources/binutils-gdb/gas/testsuite/gas/i386/bundle.s

Source group: `group-000236-bbc497235314`
Grouped report: `Docs/researches/groups/group-000236-bbc497235314_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/i386/bundle.s`
Purpose: comprehensive bundle-alignment test for ordinary and relaxable instructions. Macros generate many instruction lengths at every offset, then repeat with short/long jump patterns (`jmp`, `jz`, `jz,pt`) to verify bundling interacts correctly with relaxation. Integration role is high because it combines alignment, relaxation, and exact encoded-length accounting; risk is off-by-one padding after relaxation.
