# Research: sources/binutils-gdb/bfd/elf32-csky.c

Source group: `group-000104-f9d1a99803eb`
Grouped report: `Docs/researches/groups/group-000104-f9d1a99803eb_research.md`

## `sources/binutils-gdb/bfd/elf32-csky.c`

- Purpose: full 32-bit C-SKY ELF backend for BFD, covering relocation semantics, dynamic linking, GOT/PLT/TLS handling, linker stub generation, ELF attribute merging, GC hooks, core-note parsing, and final target registration via `elf32-target.h`.
- Important symbols/config:
  - `csky_elf_howto_table[]` is the central relocation ABI table; indices are expected to match ELF relocation numbers exactly.
  - `csky_archs[]`, `bfd_csky_arch()`, and `bfd_csky_abi()` drive arch/ABI compatibility and e_flags merging.
  - Stub machinery is built around `elf32_csky_stub_hash_entry`, `csky_elf_link_hash_table`, `elf32_csky_size_stubs()`, and `elf32_csky_build_stubs()`.
  - Dynamic-link constants include `ELF_DYNAMIC_INTERPRETER`, `PLT_ENTRY_SIZE`, `PLT_ENTRY_SIZE_P`, `GOT_MAX_SIZE`, and `TCB_SIZE`.
  - `need_reverse_bits` and `csky_get_insn_32`/`csky_put_insn_32` encode C-SKY-specific 32-bit instruction word layout handling.
- Dependencies visible here: core BFD/ELF infrastructure (`bfd.h`, `bfdlink.h`, `elf-bfd.h`, `libbfd.h`), C-SKY ABI/opcode definitions (`elf/csky.h`, `opcode/csky.h`), and local declarations in `elf32-csky.h`.
- Integration role:
  - Implements backend hooks for reloc lookup, `check_relocs`, `relocate_section`, dynamic section sizing/finalization, section GC, special symbol handling, object-attribute merging, and coredump parsing.
  - Exposes stub lifecycle entry points consumed elsewhere via `elf32-csky.h`.
  - Final macro block binds all of this into the BFD target vectors `csky_elf32_be_vec` and `csky_elf32_le_vec`.
- Risks and sharp edges:
  - The file explicitly relies on contiguous numbering between `BFD_RELOC_CKCORE_*` and `R_CKCORE_*`; any enum drift silently breaks lookup.
  - Several relocations are placeholders or marked unimplemented (`R_CKCORE_COPY` comment, many `HOWTO(...,0,0,0,...)` entries).
  - Multiple global/static flags (`check_got_overflow`, `need_reverse_bits`, `read_content_substitute`, `use_branch_stub`) make behavior stateful and harder to reason about.
  - Attribute merge code sometimes emits warnings while also setting `bfd_error_wrong_format`, so “warning” paths can still poison the link state.
  - Stub grouping and branch-range logic are complex and tightly coupled to section ordering/output layout.
- Study notes:
  - Good reading order: relocation table -> `csky_elf_check_relocs()` -> `csky_elf_relocate_section()` -> dynamic section sizing/finalization -> stub sizing/building -> attribute/e_flags merge.
  - TLS flows are split across `csky_allocate_dynrelocs()`, `csky_elf_late_size_sections()`, and the TLS relocation cases in `csky_elf_relocate_section()`.
