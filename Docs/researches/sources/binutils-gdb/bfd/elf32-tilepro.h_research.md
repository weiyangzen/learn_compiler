# Research: sources/binutils-gdb/bfd/elf32-tilepro.h

Source group: `group-000119-bf5db9546ec2`
Grouped report: `Docs/researches/groups/group-000119-bf5db9546ec2_research.md`

## `sources/binutils-gdb/bfd/elf32-tilepro.h`
- Purpose: Linux core-dump ABI constants for TILEPro, used by the 32-bit backend NOTE decoders.
- Important symbols/config:
  - `TILEPRO_PRSTATUS_*` define descriptor size and offsets for signal, pid, and register image.
  - `TILEPRO_PRPSINFO_*` plus `ELF_PR_PSARGS_SIZE` define process name/args extraction layout.
  - `TILEPRO_GREGSET_T_SIZE` sizes the `.reg` pseudosection payload.
- Dependencies/integration:
  - Consumed by `tilepro_elf_grok_prstatus` and `tilepro_elf_grok_psinfo` in `elf32-tilepro.c`.
- Risks:
  - Like the TILE-Gx header, correctness depends on exact agreement with Linux core-note struct layout.
- Study notes:
  - Simple ABI constant table; useful mainly when validating core-file parser behavior.
