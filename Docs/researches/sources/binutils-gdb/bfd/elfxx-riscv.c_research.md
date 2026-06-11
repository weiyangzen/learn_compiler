# Research: sources/binutils-gdb/bfd/elfxx-riscv.c

Source group: `group-000135-ca03af4236cf`
Grouped report: `Docs/researches/groups/group-000135-ca03af4236cf_research.md`

## `sources/binutils-gdb/bfd/elfxx-riscv.c`
- Purpose: core RISC-V ELF backend support in BFD, combining relocation metadata, ISA extension/profile parsing, subset-list management, instruction-class feature checks, and GNU property merge logic.
- Important symbols/configuration:
  - Relocation handling:
    - `howto_table[]` defines public ELF relocation semantics via `HOWTO(...)`: width, PC-relative behavior, overflow policy, masks, and special handlers.
    - `howto_table_internal[]` holds internal-only relocation encodings such as `R_RISCV_RVC_LUI`, `R_RISCV_GPREL_I/S`, `R_RISCV_TPREL_I/S`.
    - `riscv_reloc_map[]` maps BFD relocation codes to ELF relocation numbers.
    - `riscv_reloc_type_lookup`, `riscv_reloc_name_lookup`, `riscv_elf_rtype_to_howto` are the public lookup entry points.
    - `riscv_elf_add_sub_reloc` is the special handler for ADD/SUB relocations; it supports both relocatable/prelinked flows and final relocation by reading old field contents with `bfd_get` and writing back with `bfd_put`.
    - `riscv_elf_ignore_reloc` intentionally preserves relocations that need no data rewrite.
  - ISA extension modeling:
    - `riscv_implicit_subsets[]` encodes implicit extension expansion rules, with predicate helpers such as `check_implicit_for_i`, `check_implicit_for_zcf`, `check_implicit_for_zcd`.
    - `riscv_profiles_table[]` maps named RISC-V Profiles like `rva22u64`, `rva23s64`, `rvb23u64` to explicit `-march` strings.
    - `riscv_supported_std_ext`, `riscv_supported_std_z_ext`, `riscv_supported_std_s_ext`, `riscv_supported_vendor_x_ext` enumerate supported extensions and versions.
    - `EXT_DEFAULT` plus `riscv_set_default_arch` control default subset population.
  - Parsing/order logic:
    - `riscv_ext_canonical_order` and `riscv_ext_order[]` define canonical extension ordering.
    - `parse_config[]` and `riscv_get_prefix_class` distinguish `z`, `s`, `zxm`, `x`, and single-letter classes.
    - `riscv_compare_subsets`, `riscv_lookup_subset`, `riscv_add_subset`, `riscv_remove_subset`, `riscv_copy_subset_list`, `riscv_release_subset_list` manage ordered subset lists.
    - `riscv_parse_subset` is the top-level parser for `rv32/rv64` or profile-based ISA strings.
    - `riscv_parse_extensions`, `riscv_parsing_subset_version`, `riscv_parse_add_subset`, `riscv_parse_add_implicit_subsets`, `riscv_parse_check_conflicts` implement detailed parsing, implicit expansion, and validation.
    - `riscv_update_subset` and `riscv_update_subset_norvc` support incremental `.option arch`-style mutations.
    - `riscv_arch_str` rebuilds canonical architecture strings with explicit versions.
  - Instruction gating:
    - `riscv_subset_supports`, `riscv_multi_subset_supports`, and `riscv_multi_subset_supports_ext` check whether a parsed subset list satisfies an `enum riscv_insn_class`, and produce missing-extension diagnostics.
  - GNU properties:
    - `_bfd_riscv_elf_link_setup_gnu_properties` locates or creates GNU property note sections and merges `GNU_PROPERTY_RISCV_FEATURE_1_AND`.
    - `_bfd_riscv_elf_parse_gnu_properties` parses property notes from input objects.
    - `_bfd_riscv_elf_merge_gnu_properties` merges property state during linking, applying AND semantics and removal when all bits clear.
- Dependencies:
  - Includes BFD core (`bfd.h`, `libbfd.h`, `elf-bfd.h`), RISC-V ELF/opcode headers (`elf/riscv.h`, `opcode/riscv.h`, `elfxx-riscv.h`, `cpu-riscv.h` indirectly), utility libs (`libiberty.h`, `safe-ctype.h`).
  - Relies heavily on generic BFD allocation/error/property helpers: `xmalloc`, `xstrdup`, `bfd_set_error`, `_bfd_error_handler`, `_bfd_elf_get_property`, `_bfd_elf_find_property`, `bfd_make_section_with_flags`.
- Integration role:
  - This file is both backend data and policy engine. It supplies relocation descriptors to generic ELF relocation code, ISA parsing services to assembler/linker attribute handling, and GNU property behavior to ELF link-time property merging.
  - The parser side appears shared infrastructure for architecture strings, extension checks, and instruction legality decisions beyond simple linker relocation logic.
- Risks:
  - The relocation tables are large and enum-indexed; mismatches between `R_RISCV_*` numbering and table layout would be severe and subtle.
  - ISA support is encoded across many parallel tables and switch statements; adding a new extension likely requires coordinated edits in multiple places.
  - Conflict checking is explicit and incomplete by construction; unsupported combinations not encoded here may pass.
  - `riscv_compare_subsets` indexes `riscv_ext_order` with `*subset - 'a'`; it assumes expected lowercase/normalized inputs.
  - GNU property merging uses bitwise AND semantics plus external `and_prop`; mistakes here affect emitted property notes and downstream loader/tool behavior.
- Study notes:
  - Best reading order: relocation tables and lookup functions first, then subset parsing/order management, then instruction-class support checks, then GNU property routines.
  - The most reusable mental model is: parse ISA string into ordered subset list -> add implicit subsets -> check conflicts -> use list for instruction admission and canonical string regeneration.
  - For ABI/tooling work, track three tables carefully: `howto_table`, `riscv_profiles_table`, and the supported-extension arrays.
