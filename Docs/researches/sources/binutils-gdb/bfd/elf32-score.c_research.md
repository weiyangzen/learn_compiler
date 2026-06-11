# Research: sources/binutils-gdb/bfd/elf32-score.c

Source group: `group-000115-af468c0d4deb`
Grouped report: `Docs/researches/groups/group-000115-af468c0d4deb_research.md`

## `sources/binutils-gdb/bfd/elf32-score.c`
- Purpose: 32-bit SCORE ELF backend covering both SCORE3 and SCORE7 variants, with relocation decoding/application, GOT/stub management, small-data/GP-relative handling, dynamic relocation emission, section flag shaping, GC/discard helpers, and core-note support.
- Architecture split: this file contains concrete SCORE3 implementations (`s3_*`) plus dispatch wrappers (`_bfd_score_*`) that select SCORE3 vs SCORE7 by `bfd_get_mach(...)`. SCORE7 logic is referenced but not visible here, so this file is both implementation and variant multiplexer.
- Relocation model:
  - `elf32_score_howto_table[]` defines SCORE relocations, including split HI16/LO16 encodings, GP-relative forms, GOT/CALL relocs, 48-bit immediate encodings (`R_SCORE_IMM30`, `R_SCORE_IMM32`), and GNU vtable metadata relocs.
  - Nonstandard instruction-field packing is handled by custom accessors like `score3_bfd_getl32/getl48` and custom relocators such as `score_elf_hi16_reloc`, `score_elf_lo16_reloc`, `score_elf_got_lo16_reloc`, `score_elf_gprel15_reloc`, and `score_elf_final_link_relocate`.
- Important symbols/state:
  - `struct score_elf_link_hash_entry`: tracks possible dynamic reloc counts, readonly-reloc presence, stub suppression (`no_fn_stub`), and forced-local GOT conversion.
  - `struct score_got_info` and `struct score_got_entry`: central GOT planning/allocation structures, including local/global counts and a hash table of unique entries.
  - `_score_elf_section_data`: per-section backend payload with GOT info, `.pdr` discard scratch, and stored HI16 relocation address.
  - Constants like `ELF_SCORE_GP_OFFSET`, `SCORE_ELF_GOT_MAX_SIZE`, `SCORE_FUNCTION_STUB_SIZE`, and stub instruction words define ABI/codegen layout.
- Integration role in linker flow:
  - `s3_bfd_score_elf_check_relocs` scans relocs to create `.got`/`.rel.dyn`, reserve GOT entries, mark symbols needing stubs, and record dynamic-reloc pressure.
  - `s3_bfd_score_elf_early_size_sections` sizes GOT and stub space after input/output layout is known; `score_elf_sort_hash_table` reorders dynsym indices so GOT-bearing globals cluster at the end.
  - `s3_bfd_score_elf_relocate_section` resolves each relocation, including merge-section adjustments, dynamic relocation creation, GP-disp magic symbol handling, and final instruction patching through `score_elf_final_link_relocate`.
  - `s3_bfd_score_elf_finish_dynamic_symbol` emits per-symbol stubs and global GOT initializers; `s3_bfd_score_elf_finish_dynamic_sections` fills `.dynamic`, GOT headers, and sorts `.rel.dyn`.
- Dependencies and coupling: relies on generic BFD/ELF link infrastructure, ELF symbol/dynamic helpers, `hashtab.h`, and SCORE-specific definitions from `elf/score.h` and `elf32-score.h`. Many helpers assume linker-created sections (`.got`, `.rel.dyn`, `.SCORE.stub`) exist and carry backend-private state.
- Notable implementation details:
  - GP-relative handling is explicit: `_gp` is discovered from output symbols (`score_elf_assign_gp`), cached in BFD state, and used by GP relocs and GOT offset calculations.
  - SCORE small-data support maps eligible commons to `.scommon`/`SHN_SCORE_SCOMMON`.
  - Dynamic function calls use stubs in `.SCORE.stub`, not a conventional ELF PLT; stub payload includes the dynamic symbol index.
  - GOT management deduplicates entries with a hash table and distinguishes local literal/address entries from global symbol-backed entries.
  - `.pdr` cleanup logic (`s3_bfd_score_elf_discard_info` / `s3_bfd_score_elf_write_section`) compacts procedure descriptor records when referenced functions are discarded.
- Risks:
  - The backend is stateful and mutation-heavy: dynsym reordering, forced-local conversion, and GOT hash-table rewrites can invalidate assumptions if touched casually.
  - Several code paths depend on matching paired relocs or adjacent instructions (`HI16`/`LO16`, `GOT15`/`GOT_LO16`); malformed input or refactors can silently desynchronize them.
  - SCORE3 little-endian word/48-bit packing is bespoke; incorrect accessor reuse would corrupt reloc extraction/insertion.
  - There are visible rough edges: global `score3/score7` switches, comments noting uncertainty, and size-limit warnings without hard failure for oversized GOTs.
- Study notes: follow the SCORE3 path first since it is fully visible. The key mental model is `check_relocs -> sort dynsym/GOT plan -> early/late size -> relocate_section -> finish_dynamic_*`, with `score_got_info` as the long-lived state carrier.
