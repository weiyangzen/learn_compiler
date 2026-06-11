# Research: sources/binutils-gdb/bfd/elf32-tilegx.h

Source group: `group-000119-bf5db9546ec2`
Grouped report: `Docs/researches/groups/group-000119-bf5db9546ec2_research.md`

## `sources/binutils-gdb/bfd/elf32-tilegx.h`
- Purpose: constant definitions for Linux TILE-Gx core dump note layouts used by the 32-bit ELF backend.
- Important symbols/config:
  - `TILEGX_PRSTATUS_*` define size and offsets for `pr_cursig`, `pr_pid`, and `pr_reg`.
  - `TILEGX_PRPSINFO_*` define size and offsets for filename and argv text.
  - `ELF_PR_PSARGS_SIZE` and `TILEGX_GREGSET_T_SIZE` size the copied strings and register block.
- Dependencies/integration:
  - Consumed by `elf32-tilegx.c` NOTE decoders; these constants are ABI-sensitive.
- Risks:
  - Pure offset table: correctness entirely depends on matching the kernel/user-space core dump ABI.
- Study notes:
  - Minimal but important for postmortem tooling; no linker logic here.
