# Research: sources/binutils-gdb/include/elf/loongarch.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/loongarch.h`
- Purpose: LoongArch ELF ABI contract for binutils/BFD. It defines a very large relocation enum spanning dynamic linker relocs, static text/non-text relocs, relaxation markers, CFA/debug relocs, TLS/TLSDESC, and LA32R-specific forms; it also defines `e_flags` ABI/object-version masks and helper macros such as `EF_LOONGARCH_IS_DOUBLE_FLOAT`.
- Dependencies/integration: Uses `elf/reloc-macros.h` to generate the relocation enum and includes `libiberty.h`; this header is the shared numeric source of truth for assembler, linker, loader, and readelf-style consumers.
- Risks/study notes: Numeric stability is critical because many relocs are externally visible ABI. The file mixes emitted relocs with linker-internal relaxation markers (`RELAX`, `DELETE`, `ALIGN`), so study code must distinguish “real object-file ABI” from relocation-pipeline bookkeeping.
