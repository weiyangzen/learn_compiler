# Research: sources/binutils-gdb/bfd/cpu-sh.c

Source group: `group-000095-f57945f6b51d`
Grouped report: `Docs/researches/groups/group-000095-f57945f6b51d_research.md`

## `sources/binutils-gdb/bfd/cpu-sh.c`
- Purpose: declares a long chain of SuperH machine variants and bridges BFD machine IDs to opcode-layer SH feature masks.
- Important symbols/deps: exports `bfd_sh_arch`; `bfd_to_arch_table` maps `bfd_mach_sh*` values to `arch_*`/`arch_*_up` flags from `../opcodes/sh-opc.h`; helper APIs are `sh_get_arch_from_bfd_mach`, `sh_get_arch_up_from_bfd_mach`, and `sh_get_bfd_mach_from_arch_set`.
- Integration/risk/study: this file is the coupling point between BFD target selection and opcode/disassembler feature gating; adding a new SH variant requires updating both the arch chain and `bfd_to_arch_table`, or conversions return `SH_ARCH_UNKNOWN_ARCH` / hit `BFD_ASSERT`.
