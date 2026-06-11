## `sources/binutils-gdb/bfd/elfnn-aarch64.c` (chunk 1/2)

- **Purpose:** AArch64 ELF backend for BFD/linker paths, parameterized by `ARCH_SIZE == 64/32`. This chunk covers relocation metadata, GOT/PLT/TLS handling, linker stub creation, Cortex-A53 erratum workarounds, section grouping for stubs, and the main final-relocation loop for AArch64 ELF links.

- **Key configuration/macros:**
  - `ARCH_SIZE`, `AARCH64_R(...)`, `HOWTO64/HOWTO32` switch behavior between LP64 and ILP32 encodings.
  - `IS_AARCH64_TLS_RELOC`, `IS_AARCH64_TLS_RELAX_RELOC`, `IS_AARCH64_TLSDESC_RELOC` classify TLS/TLSDESC relocations and drive relaxation.
  - PLT/GOT sizing constants (`GOT_ENTRY_SIZE`, `PLT_*_SIZE`) and hardcoded instruction templates define emitted linker-generated code.
  - `ELIMINATE_COPY_RELOCS` enables logic to avoid copy relocs when safe.

- **Important data structures:**
  - `elfNN_aarch64_howto_table[]`: central relocation descriptor table mapping ELF relocations to BFD howto metadata, overflow behavior, masks, and names.
  - `elf_aarch64_local_symbol`: per-local-symbol GOT/TLS bookkeeping (`got_type`, refcount, offsets).
  - `elf_aarch64_link_hash_entry`: per-global-symbol linker state, including GOT/PLT/TLSDESC offsets and stub cache.
  - `elf_aarch64_link_hash_table`: backend-wide linker state: PLT templates, stub tables, erratum options, relr arrays, stub grouping, local ifunc hash table.
  - `elf_aarch64_stub_hash_entry`: describes generated veneers/stubs, their target section/value, kind, and emitted offset.

- **Dependencies visible here:**
  - Heavy dependence on generic BFD/ELF infrastructure: `elf-bfd.h`, `bfdlink.h`, `elfxx-aarch64.h`, relocation helpers like `_bfd_aarch64_elf_resolve_relocation`, `_bfd_aarch64_elf_put_addend`, `_bfd_elf_append_rela`, `_bfd_elf_link_read_relocs`.
  - Uses AArch64 ELF ABI constants from `elf/aarch64.h` and backend tdata from `elf_aarch64_tdata(...)`.
  - Integrates with linker callbacks (`add_stub_section`, `layout_sections_again`, undefined/overflow/warning callbacks).

- **Integration role in the link pipeline:**
  - `elfNN_aarch64_check_relocs()` is the early scan: classifies relocations, allocates/marks GOT needs, tracks dynamic reloc needs, creates GOT/ifunc sections, and counts PLT refs.
  - `elfNN_aarch64_size_stubs()` and `elfNN_aarch64_build_stubs()` perform multi-pass veneer planning/emission for out-of-range branches, BTI-compatible branches, and Cortex-A53 erratum fixes.
  - `elfNN_aarch64_relocate_section()` is the main final-link relocation pass; it resolves symbols, applies TLS relaxation, emits GOT/TLS dynamic relocations once per symbol, and writes final instruction/data fixups.
  - `bfd_elfNN_aarch64_set_options()` transfers linker command-line policy into backend state: BTI/PAC/GCS properties, erratum modes, memtag, PLT shape.

- **TLS handling visible in this chunk:**
  - File-level comment documents the intended flow: detect TLS/TLSDESC relocs, allocate double GOT entries, emit `TLS_DTPMOD`/`TLS_DTPREL`/`TLSDESC` relocations, and patch instruction sequences.
  - `aarch64_tls_transition*` and `elfNN_aarch64_tls_relax()` implement GD/IE/LE and TLSDESC relaxations by rewriting instructions and relocations in-place.
  - GOT offsets use LSB marking (`symbol_got_offset_mark*`, `symbol_tlsdesc_got_offset_mark*`) to track whether dynamic reloc/GOT initialization has already been emitted.

- **Stub/veneer logic:**
  - Range checks use `aarch64_valid_branch_p()` and `aarch64_valid_for_adrp_p()`.
  - Stub kinds include long branch, ADRP+ADD branch, BTI direct branch, and two Cortex-A53 erratum veneers.
  - Stub grouping (`group_sections`) tries to minimize veneer count while avoiding bad placement, especially around `.init`/`.fini`.

- **Erratum handling visible here:**
  - 835769: scans instruction streams for memory-op + multiply-accumulate hazard sequences, creates veneers, and later patches original code to branch to them.
  - 843419: scans for ADRP-based hazardous sequences near page boundaries, then either rewrites `ADRP -> ADR` or branches to a veneer depending on configured workaround mode.
  - Mapping symbols are used to distinguish code/data spans before scanning (`bfd_elfNN_aarch64_init_maps`, `elfNN_aarch64_section_map_add`).

- **Risks / tricky areas:**
  - Many code paths mutate both instructions and relocation records in place; correctness depends on exact sequence assumptions (`BFD_ASSERT` checks are common but not exhaustive in release builds).
  - GOT/TLSDESC “mark in LSB” convention is subtle; any offset consumer that forgets to mask bit 0 would misaddress GOT entries.
  - Stub sizing/layout is iterative and stateful; double-stub BTI cases explicitly require layout stability.
  - Erratum scans rely on local instruction pattern matching and mapping-symbol accuracy; malformed/missing mapping symbols could affect detection.
  - Shared-vs-static, PIC-vs-non-PIC, default/protected/undefweak, and IFUNC cases all fork relocation behavior heavily; regressions are likely in edge combinations.

- **Study notes:**
  - Read this chunk as four layers: relocation metadata table, linker state structures, stub/erratum machinery, then final relocation/TLS relaxation.
  - The most important execution paths are `elfNN_aarch64_check_relocs()`, `elfNN_aarch64_size_stubs()`, `elfNN_aarch64_tls_relax()`, `elfNN_aarch64_final_link_relocate()`, and `elfNN_aarch64_relocate_section()`.
  - Hardcoded instruction templates and opcode macros are not just data: they are part of linker code generation ABI and must match the relocation logic exactly.
  - This is only a partial file view; later functions may complete symbol sizing/special-symbol behavior and backend registration.
