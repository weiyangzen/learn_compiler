# Research: sources/binutils-gdb/bfd/elf32-mips.c

Source group: `group-000111-08466798e1a5`
Grouped report: `Docs/researches/groups/group-000111-08466798e1a5_research.md`

## `sources/binutils-gdb/bfd/elf32-mips.c`
Purpose: 32-bit MIPS ELF backend with support for several ABI/format variants: standard REL-based MIPS ELF, traditional MIPS page-size variants, FreeBSD flavor, IRIX compatibility behavior, MIPS16, microMIPS, TLS, ECOFF `.mdebug`, Linux core notes, and optional VxWorks RELA-based output.

Important symbols/configuration:
- Major relocation tables:
  - `elf_mips_howto_table_rel` / `_rela` for base MIPS relocations,
  - `elf_mips16_howto_table_rel` / `_rela` for MIPS16,
  - `elf_micromips_howto_table_rel` / `_rela` for microMIPS.
- Extra singleton HOWTOs cover GNU or target extensions: `elf_mips_gnu_pcrel32`, `elf_mips_gnu_rel16_s2`, `elf_mips_gnu_vtinherit_howto`, `elf_mips_gnu_vtentry_howto`, `elf_mips_copy_howto`, `elf_mips_jump_slot_howto`, `elf_mips_eh_howto`, and `elf_mips_ctor64_howto`.
- ABI/format macros:
  - `ABI_N32_P(abfd)` rejects N32 here.
  - `SGI_COMPAT(abfd)` selects IRIX symbol-table semantics.
  - `MIPS_RESERVED_GOTNO` fixes reserved GOT header entries.
- GP handling is explicit:
  - `mips_elf_assign_gp` resolves `_gp`,
  - `mips_elf_final_gp` caches or synthesizes GP,
  - `_bfd_mips_elf32_gprel16_reloc`, `mips_elf_gprel32_reloc`, `gprel32_with_gp`, `mips16_gprel_reloc` implement GP-relative reloc processing.
- Relocation mapping tables `mips_reloc_map`, `mips16_reloc_map`, `micromips_reloc_map` bridge BFD reloc enums to ELF relocation numbers.

Dependencies:
- This file is a thin architecture-specific front-end over a large shared MIPS backend in `elfxx-mips.h` and many `_bfd_mips_*` helpers.
- It also depends on ECOFF debug support headers and `ecoffswap.h` for `.mdebug`.
- VxWorks support depends on `elf-vxworks.h`.
- ELF target generation is delegated repeatedly to `elf32-target.h` with different macro sets.

Integration role:
- Type/name/howto resolution is centralized in `mips_elf32_reloc_type_lookup*`, `mips_elf32_reloc_name_lookup*`, `mips_elf32_rtype_to_howto`, and `mips_info_to_howto*`.
- This file decides frontend policy that shared MIPS code needs:
  - REL vs RELA behavior,
  - IRIX-compatible symbol-table partitioning (`mips_elf_sym_is_global`, `mips_elf32_elfsym_local_is_section`),
  - object acceptance and arch/mach selection (`mips_elf32_object_p`),
  - local label syntax (`$...` via `mips_elf_is_local_label_name`),
  - Linux core-note parsing/writing,
  - hiding `_gp_disp` during link output.
- Backend registration macros expose a large MIPS feature set: dynamic sections, relaxation, GC, synthetic symbols, segment map edits, discard handling, special symbol logic, and final link.
- The file instantiates several target vectors by redefining macros and including `elf32-target.h` multiple times:
  - SGI-ish `elf32-{big,little}mips`,
  - traditional `elf32-trad{big,little}mips`,
  - FreeBSD traditional targets,
  - optional VxWorks variants with different dynamic-reloc conventions and RELA defaults.

Risks:
- The relocation matrix is extensive and split across base/MIPS16/microMIPS plus REL/RELA; mismatches between mapping tables and HOWTO arrays would be easy to introduce.
- GP-relative relocations rely on `_gp` discovery or synthesized values; missing or wrong `_gp` produces dangerous reloc diagnostics.
- Several comments call out ABI quirks and historical oddities: IRIX bad symbol tables, ABI doc typo for `R_MIPS_PC16`, special-cased GNU extensions, and mixed reuse of `R_MIPS_PC32`.
- The file uses repeated macro reconfiguration and multiple `#include "elf32-target.h"` passes; this is powerful but makes control flow and final target definitions harder to reason about than ordinary C code.
- VxWorks flips major backend assumptions: RELA enabled, GOT header size changed, alternate dynamic symbol finish function, alternate hash table creator.

Study notes:
- Separate “frontend glue” from “real relocation/link logic”: much of the heavy lifting is intentionally pushed into `_bfd_mips_*` helpers outside this file.
- The easiest reading path is: relocation tables -> lookup/mapping functions -> GP relocation helpers -> object/core-note utilities -> backend macro wiring.
- For ABI behavior, watch how `SGI_COMPAT`, page-size macros, and repeated `elf32-target.h` inclusions generate multiple concrete target personalities from one source file.
