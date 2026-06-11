# Research: sources/binutils-gdb/bfd/elfn32-mips.c

Source group: `group-000129-706a01a82e55`
Grouped report: `Docs/researches/groups/group-000129-706a01a82e55_research.md`

## `sources/binutils-gdb/bfd/elfn32-mips.c`
Purpose: BFD backend implementation for 32-bit MIPS ELF using the N32 ABI, with runtime switching between SGI/IRIX-compatible behavior and “traditional” MIPS ELF behavior. The visible portion is dominated by relocation metadata and small relocation helpers, then ends by wiring this file into BFD’s `elf32-target.h` target-template system for several target vectors.

Important symbols and configuration:
- ABI/compat macros:
  - `ABI_N32_P(abfd)` checks `EF_MIPS_ABI2` to recognize N32 objects.
  - `SGI_COMPAT(abfd)` delegates to `elf_n32_mips_irix_compat`; this changes symbol-table splitting and bad-symtab handling.
  - `MIPS_RESERVED_GOTNO` and `elf_backend_got_header_size` reserve two GOT entries.
- Relocation tables:
  - `elf_mips_howto_table_rel` / `elf_mips_howto_table_rela` define core MIPS relocation semantics for REL vs RELA.
  - `elf_mips16_*` and `elf_micromips_*` provide parallel howto tables for MIPS16 and microMIPS encodings.
  - Standalone howtos cover GNU vtable relocs, compact EH / PC-relative relocs, `COPY`, and `JUMP_SLOT`.
- Relocation dispatch:
  - `mips_reloc_map`, `mips16_reloc_map`, `micromips_reloc_map` translate generic BFD relocation codes to backend-specific ELF relocation numbers.
  - `bfd_elf32_bfd_reloc_type_lookup`, `bfd_elf32_bfd_reloc_name_lookup`, and `mips_elf_n32_rtype_to_howto` are the main lookup layer from BFD/API names to concrete `reloc_howto_type`.
- GP-relative handling:
  - `mips_elf_assign_gp` finds `_gp` in output symbols and caches it in BFD state.
  - `mips_elf_final_gp` centralizes when GP must exist and when a synthetic value is acceptable for relocatable output.
  - `mips_elf_gprel16_reloc`, `mips_elf_literal_reloc`, `mips_elf_gprel32_reloc`, `gprel32_with_gp`, `mips16_gprel_reloc` implement GP-sensitive fixups.
- Object/core-file helpers:
  - `mips_elf_n32_object_p` validates N32 input, sets machine, and marks IRIX symbol tables as unreliable.
  - `elf32_mips_grok_prstatus`, `elf32_mips_grok_psinfo`, `elf_n32_mips_grok_freebsd_prstatus`, `elf32_mips_write_core_note` handle Linux/FreeBSD core note parsing/writing.
  - `mips_elf_n32_mkobject` sets `EF_MIPS_ABI2` on newly created objects.
  - `mips_elf32_ecoff_debug_swap` bridges `.mdebug` ECOFF debug data into ELF handling.

Dependencies and visible coupling:
- Heavy dependence on generic ELF/BFD infrastructure from `elf-bfd.h`, `bfdlink.h`, `genlink.h`, and especially MIPS-specific shared logic in `elfxx-mips.h`.
- Many special-function callbacks are external shared helpers, e.g. `_bfd_mips_elf_generic_reloc`, `_bfd_mips_elf_hi16_reloc`, `_bfd_mips_elf_lo16_reloc`, `_bfd_mips_elf_got16_reloc`, `_bfd_mips_elf_relocate_section`.
- ECOFF debug support pulls in `coff/*` and `ecoffswap.h`; `.mdebug` is treated as a live ABI/debugging integration point.
- Final `#define` block binds this file into BFD backend hooks, then re-includes `elf32-target.h` three times to materialize SGI-ish, traditional, and FreeBSD-flavored target vectors.

Integration role:
- This file is the N32 MIPS backend “policy layer”: it defines relocation encoding tables, ABI quirks, GP handling rules, core-note support, and target-vector configuration, while delegating most shared relocation/link logic to `elfxx-mips`.
- It also mediates between frontend BFD relocation codes and raw ELF relocation numbers, which is ABI/binary-tooling critical because assemblers, linkers, disassemblers, and core-file readers all consume this mapping.

Risks and edge cases visible here:
- Multiple comments explicitly note unsupported or intentionally incomplete behavior:
  - `R_MIPS_INSERT_A`, `R_MIPS_INSERT_B`, `R_MIPS_DELETE` are marked “FIXME: Not handled correctly.”
  - REL support for `R_MIPS_HIGHER`/`R_MIPS_HIGHEST` and the microMIPS analogs is intentionally omitted due to hard addend reconstruction heuristics.
  - `bfd_elf32_bfd_reloc_type_lookup` explicitly defaults to RELA even though the backend supports both REL and RELA.
- GP handling is fragile by design:
  - Missing `_gp` becomes a dangerous relocation in final links.
  - Relocatable links sometimes synthesize GP from section VMA, which is a backend convention rather than symbol-derived truth.
- The local/external checks in `mips_elf_literal_reloc`, `mips_elf_gprel32_reloc`, and `mips16_gprel_reloc` are subtle and easy to misread because they rely on `BSF_SECTION_SYM` and `BSF_LOCAL` combinations.
- Runtime SGI compatibility changes symbol-table semantics (`mips_elf_sym_is_global`, `mips_elf_n32_elfsym_local_is_section`) and marks symbol tables bad under IRIX, so consumers must not assume normal ELF local/global ordering.
- Core-note parsing is layout-sensitive and hard-coded to specific descriptor sizes (`440`, `128`), so ABI drift would break decoding.

Study notes:
- Read this file in three passes: relocation table shape, GP-relative helper flow, then backend hook wiring at the end.
- The most important conceptual seam is “metadata here, algorithms in `elfxx-mips`”: most `HOWTO` entries name an external special-function callback, so understanding actual relocation effects requires following those shared helpers.
- For ABI work, compare REL vs RELA entries carefully: the main difference is `partial_inplace` and `src_mask` handling, which affects how addends are recovered.
- For target bring-up, the repeated `elf32-target.h` inclusion pattern is essential: the `#define` set immediately above each include determines which concrete BFD target vector gets emitted.
