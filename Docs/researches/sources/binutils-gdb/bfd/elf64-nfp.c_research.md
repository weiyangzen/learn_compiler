# Research: sources/binutils-gdb/bfd/elf64-nfp.c

Source group: `group-000125-d17289ab5935`
Grouped report: `Docs/researches/groups/group-000125-d17289ab5935_research.md`

## `sources/binutils-gdb/bfd/elf64-nfp.c`
- Purpose: Minimal ELF64 backend for NFP that mainly recognizes machine variants, special section types, and relocation names, but intentionally does not perform real relocation work.
- Important symbols/configuration:
  - `elf_nfp_howto_table`: relocation descriptors built with `NFP_HOWTO`; every relocation uses the no-op `elf64_nfp_reloc`.
  - `elf64_nfp_object_p`: normalizes unofficial `e_machine` values (`E_NFP_MACH_3200`, `E_NFP_MACH_6000`) into `EM_NFP` plus `e_flags`, then sets `bfd_arch_nfp`.
  - `elf64_nfp_section_from_shdr`: recognizes NFP-specific section types `SHT_NFP_INITREG`, `SHT_NFP_MECONFIG`, and `SHT_NFP_UDEBUG`.
  - `elf64_nfp_info_to_howto`: validates relocation type and assigns the matching howto.
  - Target macros configure a little-endian-only backend with `ELF_MAXPAGESIZE 1`.
- Dependencies/integration:
  - Hooks into generic ELF64 target generation via `elf64-target.h`.
  - Uses `elf/nfp.h` for machine IDs, flags, section types, and relocation enums.
  - Backend coverage is intentionally narrow: object identification, section creation, and relocation metadata exposure.
- Risks / sharp edges:
  - Relocations are all semantic no-ops here; comments say the NFP toolchain is expected to resolve them before the final ELF file is created.
  - `elf64_nfp_reloc_type_lookup` and `elf64_nfp_reloc_name_lookup` always return `NULL`, so generic BFD reloc-code/name lookup support is effectively absent.
  - `elf64_nfp_object_p` only recognizes the visible machine variants; other `e_flags` / machine combinations fall through with minimal validation.
- Study notes:
  - This file is a thin compatibility shim, not a full linker backend.
  - The main things to inspect are machine normalization in `elf64_nfp_object_p` and the deliberate “display names but do nothing” relocation policy.
  - If tracing NFP relocation behavior, this file suggests the interesting work happens earlier in the external NFP toolchain, not inside BFD here.
