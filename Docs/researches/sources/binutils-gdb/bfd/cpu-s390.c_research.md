# Research: sources/binutils-gdb/bfd/cpu-s390.c

Source group: `group-000095-f57945f6b51d`
Grouped report: `Docs/researches/groups/group-000095-f57945f6b51d_research.md`

## `sources/binutils-gdb/bfd/cpu-s390.c`
- Purpose: registers BFD arch descriptors for S/390 31-bit and 64-bit targets; `bfd_s390_arch` is the exported root.
- Important symbols/deps: macro `N(...)` fills `bfd_arch_info_type`; uses `bfd_arch_s390`, `bfd_mach_s390_31`, `bfd_mach_s390_64`, and default BFD callbacks from `libbfd.h`.
- Integration/risk/study: `BFD_DEFAULT_TARGET_SIZE` decides which variant is default and which is chained via `next`; changing defaults affects canonical target naming and matching.
