# Research: sources/binutils-gdb/bfd/hosts/alphalinux.h

Source group: `group-000138-fc4b3fd35d25`
Grouped report: `Docs/researches/groups/group-000138-fc4b3fd35d25_research.md`

## `sources/binutils-gdb/bfd/hosts/alphalinux.h`
- Purpose: Alpha/Linux host-specific settings for traditional core-file handling.
- Important symbols/config:
  - `TRAD_CORE_EXTRA_SIZE_ALLOWED 4096`: allows extra trailing bytes in core files.
  - `TRAD_UNIX_CORE_FILE_FAILING_SIGNAL(abfd)`: extracts the failing signal from `trad_core_data`.
- Dependencies:
  - Assumes `abfd->tdata.trad_core_data` layout from the trad-core implementation.
- Integration role:
  - Supplies per-host policy knobs consumed by generic traditional core-file code.
- Risks:
  - Hard-codes a size-growth allowance based on a comment about Linux dumping `struct task_struct`.
- Study notes:
  - Very small but ABI-sensitive host override.
