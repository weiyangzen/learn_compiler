# Research: sources/binutils-gdb/bfd/elfxx-mips.h

Source group: `group-000135-ca03af4236cf`
Grouped report: `Docs/researches/groups/group-000135-ca03af4236cf_research.md`

## `sources/binutils-gdb/bfd/elfxx-mips.h`
- Purpose: shared MIPS ELF backend interface for BFD. This header centralizes backend entry points, small relocation helpers, and `elf_backend_*` macro bindings that plug MIPS behavior into generic ELF code.
- Important symbols/configuration:
  - `enum reloc_check { check_std, check_inplace, check_shuffle }` classifies relocation range-check behavior.
  - `MIPS_DEFAULT_R6` defaults to `0`, so consumers can override it externally.
  - Large `extern` surface declares object/section hooks, symbol processing, dynamic linking, relocation, relaxation, GC, ECOFF debug parsing, stub/PLT support, ABI-flag access, and GNU-style backend hooks.
  - Inline helpers:
    - `gprel16_reloc_p` recognizes GP-relative relocation kinds across MIPS16 and microMIPS.
    - `literal_reloc_p` recognizes literal relocations.
    - `_bfd_mips_elf_sign_extend` performs generic sign extension for a bit width.
  - Backend integration macros such as `elf_backend_common_definition`, `elf_backend_special_sections`, `elf_backend_init_file_header`, and `elf_backend_record_xhash_symbol` map generic ELF backend slots to MIPS implementations.
  - `elf_backend_always_renumber_dynsyms true` is a notable policy choice.
- Dependencies:
  - Includes ELF common/internal definitions plus `elf/mips.h`.
  - Uses core BFD/ELF types like `bfd`, `asection`, `arelent`, `Elf_Internal_Sym`, `bfd_link_info`, `elf_link_hash_entry`, and ABI-specific types such as `elf_internal_abiflags_v0`.
- Integration role:
  - Acts as the contract between generic BFD ELF machinery and MIPS-specific implementation files.
  - The macro aliases are the key bridge: generic backend code refers to `elf_backend_*`, while MIPS supplies concrete handlers here.
- Risks:
  - The API surface is large and tightly coupled; signature drift between declarations and definitions would be costly.
  - Inline relocation predicates hardcode relocation enums; missing new ISA/ABI relocation kinds would silently misclassify behavior.
  - Backend macro bindings are global and compile-time driven, so misuse or conflicting inclusion patterns could be difficult to debug.
- Study notes:
  - Read this as an index of MIPS backend responsibilities: object lifecycle, relocation, dynamic sections, relaxation, symbol attributes, and debug/unwind support.
  - The inline helpers expose recurring concepts worth tracing in implementations: GP-relative handling, literal relocations, relocation shuffling, and sign extension.
