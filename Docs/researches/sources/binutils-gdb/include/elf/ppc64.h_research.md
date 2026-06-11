# Research: sources/binutils-gdb/include/elf/ppc64.h

Source group: `group-000481-cac5bc7ab8db`
Grouped report: `Docs/researches/groups/group-000481-cac5bc7ab8db_research.md`

## `sources/binutils-gdb/include/elf/ppc64.h`
- Purpose: PPC64 ABI header defining relocations across classic ELFv1, TLS, ELFv2, Power9/Power10 additions, inline local-entry encoding helpers, and PPC64-specific dynamic tags.
- Important symbols: `EF_PPC64_ABI`, `STO_PPC64_LOCAL_MASK`, `ppc64_decode_local_entry`, `PPC64_LOCAL_ENTRY_OFFSET`, and `DT_PPC64_*` govern function-entry semantics and loader/linker optimization metadata.
- Integration role: The inline helpers make this header more than constants; callers can compute local-entry byte offsets from `st_other` directly.
- Risks/study notes: As with PPC32, some relocs are internal-only under non-generator mode. ELFv2 local-entry bits are subtle ABI semantics, not decorative metadata; mishandling them breaks TOC setup and function entry selection.
