# Research: sources/binutils-gdb/bfd/elf64-tilegx.c

Source group: `group-000126-bac81ea02019`
Grouped report: `Docs/researches/groups/group-000126-bac81ea02019_research.md`

## `sources/binutils-gdb/bfd/elf64-tilegx.c`
Purpose: Thin ELF64 TILE-Gx backend wrapper. Most target logic is delegated to shared TILE-Gx helpers; this file mainly supplies Linux core-note parsing and binds ELF backend hooks/macros for big- and little-endian target vectors.

Important symbols/configuration:
- Core-note support:
  - `tilegx_elf_grok_prstatus` parses signal, pid, and GPR area from a `NT_PRSTATUS` note, then creates a `.reg` pseudo-section.
  - `tilegx_elf_grok_psinfo` parses program name and command line from `NT_PRPSINFO`, trimming a trailing space.
- Target identity/config:
  - `ELF_ARCH`, `ELF_TARGET_ID`, `ELF_MACHINE_CODE`, `ELF_MAXPAGESIZE`, `ELF_COMMONPAGESIZE`
  - big- and little-endian vectors: `tilegx_elf64_be_vec`, `tilegx_elf64_le_vec`
- Backend hooks are almost entirely delegated to shared TILE-Gx entry points such as:
  - `tilegx_reloc_type_class`, `tilegx_reloc_name_lookup`, `tilegx_elf_link_hash_table_create`
  - `tilegx_elf_check_relocs`, `tilegx_elf_adjust_dynamic_symbol`, `tilegx_elf_relocate_section`
  - `tilegx_elf_finish_dynamic_symbol`, `tilegx_elf_finish_dynamic_sections`
- ELF backend policy bits:
  - GOT/PLT enabled, readonly PLT, PLT alignment `6` (64-byte L2 line), dynrelro enabled, RELA format, default non-exec stack.

Dependencies/integration role:
- Includes shared implementation headers `elfxx-tilegx.h` and `elf64-tilegx.h`; this file is mostly the target-registration shell around that common code.
- Integrates with generic `elf64-target.h` machinery to instantiate both endian variants.

Risks/study notes:
- Functional behavior is largely elsewhere; the local code mainly matters for core dump ABI offsets and backend macro wiring.
- The core-note parsing hardcodes Linux struct layout via constants from `elf64-tilegx.h`; layout drift would break debugger/corefile interoperability.
- Because nearly all interesting linker hooks are delegated, effective study of relocation/link semantics requires the shared TILE-Gx implementation, not this file alone.
