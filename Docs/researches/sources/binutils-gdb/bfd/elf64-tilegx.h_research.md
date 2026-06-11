# Research: sources/binutils-gdb/bfd/elf64-tilegx.h

Source group: `group-000126-bac81ea02019`
Grouped report: `Docs/researches/groups/group-000126-bac81ea02019_research.md`

## `sources/binutils-gdb/bfd/elf64-tilegx.h`
Purpose: Small ABI-layout header for TILE-Gx Linux core dump note parsing. It defines sizes and field offsets used by `elf64-tilegx.c`.

Important symbols/configuration:
- `TILEGX_PRSTATUS_SIZEOF`, `TILEGX_PRSTATUS_OFFSET_PR_CURSIG`, `TILEGX_PRSTATUS_OFFSET_PR_PID`, `TILEGX_PRSTATUS_OFFSET_PR_REG`
- `TILEGX_PRPSINFO_SIZEOF`, `TILEGX_PRPSINFO_OFFSET_PR_FNAME`, `TILEGX_PRPSINFO_OFFSET_PR_PSARGS`
- `ELF_PR_PSARGS_SIZE`
- `TILEGX_GREGSET_T_SIZE`

Dependencies/integration role:
- Consumed directly by `tilegx_elf_grok_prstatus` and `tilegx_elf_grok_psinfo` to decode note payloads without depending on host C struct layouts.
- Acts as a stable ABI shim between Linux core dump format and BFD’s pseudo-section/core metadata generation.

Risks/study notes:
- Values are pure constants, so correctness depends entirely on matching the kernel/user ABI.
- This header is narrow but high-impact: wrong offsets would silently corrupt parsed core metadata and register extraction.
