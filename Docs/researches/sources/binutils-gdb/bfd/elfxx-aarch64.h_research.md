# Research: sources/binutils-gdb/bfd/elfxx-aarch64.h

Source group: `group-000133-d7bd353441c9`
Grouped report: `Docs/researches/groups/group-000133-d7bd353441c9_research.md`

## `sources/binutils-gdb/bfd/elfxx-aarch64.h`
Purpose: public backend header for AArch64 ELF support. It declares cross-file entry points, backend data structures, and configuration enums/macros used by the AArch64 BFD implementation.

Important symbols/configuration:
- `aarch64_plt_type` models PLT hardening modes: `PLT_NORMAL`, `PLT_BTI`, `PLT_PAC`, `PLT_BTI_PAC`.
- `aarch64_feature_marking_report` and `aarch64_gcs_type` encode linker policy for missing BTI/GCS markings and whether GCS is forced, inferred, or disabled.
- `struct aarch64_protection_opts` bundles BTI/PAC/GCS-related linker options; `struct aarch64_memtag_opts` does the same for MTE/memtag behavior.
- `struct elf_aarch64_obj_tdata` extends `elf_obj_tdata` with local symbol descriptors, ABI warning toggles, merged GNU property bits, software-protection policy, object-attribute merge status, and issue counters.
- Header also exposes page helpers `PG`/`PG_OFFSET`, ADR/ADRP opcode constants, and declares backend hook functions for stubs, packed relative relocs, core notes, GNU properties, and object attributes.

Dependencies/integration:
- This header is the contract between generic ELF code and AArch64-specific source files; macros like `elf_backend_parse_gnu_properties` and `elf_backend_fixup_gnu_properties` wire backend functions into generic paths.
- Consumers include both ELF32 and ELF64 AArch64 backends, linker stub builders, and property/object-attribute code.

Risks:
- Policy state is concentrated in `elf_aarch64_obj_tdata`; incorrect initialization of `sw_protections`, `oa_merge_done`, or issue counters changes linker diagnostics and output markings.
- Mixed responsibilities in one tdata struct mean ABI warnings, GNU properties, and hardening policy are coupled operationally even if conceptually separate.

Study notes:
- Use this file as the map for the AArch64 backend: it tells you which features exist and where implementation lives.
- The most useful anchor is `elf_aarch64_obj_tdata`, since nearly all higher-level AArch64 linker policy flows through it.
