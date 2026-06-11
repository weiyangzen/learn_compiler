# Research: sources/binutils-gdb/bfd/elfxx-riscv.h

Source group: `group-000135-ca03af4236cf`
Grouped report: `Docs/researches/groups/group-000135-ca03af4236cf_research.md`

## `sources/binutils-gdb/bfd/elfxx-riscv.h`
- Purpose: public/internal header for the RISC-V ELF backend, exposing relocation lookup APIs, ISA subset data structures and parsing helpers, option plumbing, and GNU property hooks.
- Important symbols/configuration:
  - `RISCV_UNKNOWN_VERSION` is `-1` and drives deferred/default version resolution.
  - `riscv_plt_type` defines PLT modes: `PLT_NORMAL` and `PLT_ZICFILP_UNLABELED`.
  - `struct riscv_elf_params` currently exposes two link/backend knobs:
    - `relax_gp` for GP-relative relaxation.
    - `check_uleb128` for validating non-zero addends on `SUB_ULEB128`.
  - Relocation APIs:
    - `riscv_reloc_name_lookup`
    - `riscv_reloc_type_lookup`
    - `riscv_elf_rtype_to_howto`
  - ISA subset model:
    - `struct riscv_subset_t` stores extension name and version in a linked list.
    - `riscv_subset_list_t` tracks `head`, `tail`, and cached `arch_str`.
    - `riscv_parse_subset_t` packages parser state: subset list, error callback, `xlen`, `isa_spec`, and whether unknown prefixed extensions should be rejected.
  - Parser/list utility exports include `riscv_parse_subset`, `riscv_add_subset`, `riscv_lookup_subset`, `riscv_update_subset`, `riscv_update_subset_norvc`, `riscv_arch_str`, `riscv_compare_subsets`, `riscv_copy_subset_list`, `riscv_subset_supports`, `riscv_multi_subset_supports`, and `riscv_multi_subset_supports_ext`.
  - GNU property integration exports:
    - `_bfd_riscv_elf_link_setup_gnu_properties`
    - `_bfd_riscv_elf_parse_gnu_properties`
    - `_bfd_riscv_elf_merge_gnu_properties`
    - `#define elf_backend_parse_gnu_properties _bfd_riscv_elf_parse_gnu_properties`
- Dependencies:
  - Includes ELF common/internal headers, `opcode/riscv.h`, and `cpu-riscv.h`.
  - Exposes BFD-facing signatures using `bfd`, `bfd_link_info`, `reloc_howto_type`, `elf_property`, and `enum riscv_insn_class`.
- Integration role:
  - Serves as the declaration boundary between `elfxx-riscv.c` and the rest of BFD/binutils.
  - The final macro binding makes the RISC-V GNU property parser visible through the generic ELF backend hook mechanism.
- Risks:
  - The parser/list APIs expose mutable linked-list ownership; callers must pair construction/copy with `riscv_release_subset_list`.
  - `riscv_parse_subset_t` depends on externally provided storage (`xlen`, `isa_spec`) and callback correctness.
  - As with the C file, feature support is spread across enum-based APIs; extending instruction classes or properties requires synchronized updates.
- Study notes:
  - This header is the quickest map of the RISC-V backend’s callable surface.
  - The most important conceptual split is between relocation lookup APIs and ISA-subset parsing/validation APIs; both are consumed by backend/linker/assembler-side code.
