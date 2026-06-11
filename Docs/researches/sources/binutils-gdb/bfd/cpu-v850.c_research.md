# Research: sources/binutils-gdb/bfd/cpu-v850.c

Source group: `group-000095-f57945f6b51d`
Grouped report: `Docs/researches/groups/group-000095-f57945f6b51d_research.md`

## `sources/binutils-gdb/bfd/cpu-v850.c`
- Purpose: declares V850-family machine variants for the “old gcc ABI”, encoded directly in printable names like `v850e:old-gcc-abi`.
- Important symbols/deps: macro `N(...)` appends `:old-gcc-abi`; exports `bfd_v850_arch` and a variant chain in `arch_info_struct`.
- Integration/risk/study: variant naming is ABI-significant, not just cosmetic; the `v850e2v4` entry reuses `bfd_mach_v850e3v5` in this snippet, which is worth verifying before edits because it is either an aliasing choice or a suspicious constant reuse.
