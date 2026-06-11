# Research: sources/binutils-gdb/bfd/elf64-mips.c

Source group: `group-000125-d17289ab5935`
Grouped report: `Docs/researches/groups/group-000125-d17289ab5935_research.md`

## `sources/binutils-gdb/bfd/elf64-mips.c`
- Purpose: BFD backend for 64-bit MIPS ELF, with custom handling for the MIPS NewABI relocation encoding where one external relocation can encode up to three logical relocations. The file also wires target-specific object parsing, GP-relative relocations, core-note support, ECOFF `.mdebug` interop, and target registration.
- Important symbols/configuration:
  - `mips_elf64_howto_table_rel` / `_rela`, plus parallel `mips16_*` and `micromips_*` tables: the central relocation descriptors.
  - `mips_reloc_map`, `mips16_reloc_map`, `micromips_reloc_map`: map generic BFD reloc codes to backend relocation IDs.
  - `mips_elf64_swap_reloc*_in/out` and `mips_elf64_be_swap_reloc*_in/out`: convert between packed ELF64/MIPS relocation records and BFD internal forms; the “be” helpers expand/pack one external entry into three internal relocs.
  - `mips_elf64_slurp_one_reloc_table`, `mips_elf64_slurp_reloc_table`, `mips_elf64_write_rel`, `mips_elf64_write_rela`: custom read/write path for relocation sections.
  - `mips_elf64_assign_gp`, `mips_elf64_final_gp`, `mips_elf64_gprel16_reloc`, `mips_elf64_gprel32_reloc`, `mips_elf64_literal_reloc`, `mips16_gprel_reloc`: GP and GP-relative relocation handling.
  - `mips_elf64_size_info`: key backend descriptor; notably sets `internal relocations per external relocations = 3`.
  - Macro configuration at the end binds many `_bfd_mips_elf_*` helpers and instantiates multiple targets by re-including `elf64-target.h`.
- Dependencies/integration:
  - Relies heavily on generic ELF/BFD infrastructure and shared MIPS helpers from `elfxx-mips.h`.
  - Pulls in ECOFF swap support to service `.mdebug`, despite comments saying 64-bit ABI is not supposed to use ECOFF.
  - Integrates into BFD by defining `elf_backend_*` and `bfd_elf64_*` hooks, then generating SGI-style, traditional SysV-style, and FreeBSD-flavored MIPS64 targets.
- Risks / sharp edges:
  - File header explicitly calls out unsupported or likely-wrong areas: REL handling, GOT-related RELA handling, untested MIPS16 support, unsupported combined `RSS_*` relocs, missing NewABI GOT support.
  - `bfd_elf64_bfd_reloc_type_lookup` contains a `FIXME` and always defaults lookup to RELA howtos.
  - Several relocation types are `EMPTY_HOWTO` or marked `FIXME: Not handled correctly`.
  - `mips_elf64_slurp_one_reloc_table` hard-asserts on `RSS_GP`, `RSS_GP0`, `RSS_LOC`, so some valid-but-unimplemented encodings abort rather than degrade gracefully.
  - Write-side merging assumes follow-on relocs at the same address with absolute-zero symbols can be folded into `r_type2`/`r_type3`; correctness depends on relocation ordering and encoding conventions.
- Study notes:
  - Start with `mips_elf64_size_info` and backend macros to see how BFD dispatches into this file.
  - Then trace the relocation lifecycle: `*_swap_*` -> `mips_elf64_slurp_*` -> `mips_elf64_rtype_to_howto` / GP-specific reloc handlers -> `mips_elf64_write_*`.
  - The main conceptual difference from normal ELF backends is the 3-in-1 relocation encoding; most other code exists to preserve that model through BFD’s generic APIs.
