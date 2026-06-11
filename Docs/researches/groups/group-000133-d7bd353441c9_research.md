## `sources/binutils-gdb/bfd/elfnn-riscv.c`
Purpose: templated `NN`-bit RISC-V ELF backend for BFD. It owns most linker-time RISC-V policy: relocation classification/application, GOT/PLT/TLS/IFUNC allocation, relaxation, ELF attribute merging, GNU property handling, and core-note support. `ARCH_SIZE`/`elfNN-target.h` make the same body serve 32-bit and 64-bit backends.

Important symbols/configuration:
- Dynamic-reloc policy is macro-driven: `RISCV_NEED_DYNAMIC_RELOC`, `RISCV_GENERATE_DYNAMIC_RELOC`, `RISCV_COPY_INPUT_RELOC`, `RISCV_RESOLVED_LOCALLY`, `RISCV_TLS_GD_IE_NEED_DYN_RELOC`. These encode subtle PIC/PIE/shared/static/IFUNC/TLS rules.
- Backend state lives in `riscv_elf_link_hash_table` and `_bfd_riscv_elf_obj_tdata`; notable fields are local IFUNC hash state, PLT sizing/generators, `gnu_and_prop`, `plt_type`, TLS type tracking, and cached alignment data for relaxation.
- PLT generation is split between normal and `PLT_ZICFILP_UNLABELED` modes via `setup_plt_values`, with actual instruction emission in `riscv_make_plt_*`.
- Core link pipeline is visible in `riscv_elf_check_relocs` -> `riscv_elf_adjust_dynamic_symbol` -> `riscv_elf_late_size_sections` -> `riscv_elf_relocate_section` -> `riscv_elf_finish_dynamic_symbol` -> `riscv_elf_finish_dynamic_sections`.
- Relaxation is a major subsystem: `_bfd_riscv_relax_section` drives call/JAL/LUI/PCREL/TLS-LE/alignment rewrites, using delete relocs (`R_RISCV_DELETE`, `R_RISCV_DELETE_AND_RELAX`) and pc-relative bookkeeping (`riscv_pcrel_relocs`, `riscv_pcgp_relocs`).

Dependencies/integration:
- Deeply coupled to generic ELF/BFD internals: hash tables, section creation, dyn reloc lists, backend hooks, symbol callbacks, `elf_hash_table`, `elf_section_data`, `_bfd_elf_*`.
- Uses RISC-V ISA encoding helpers/macros from `elfxx-riscv.h`, `elf/riscv.h`, and `opcode/riscv.h` to synthesize and patch instructions.
- Integration is finalized through many `#define elf_backend_* ...` hook bindings before `#include "elfNN-target.h"`.

Risks:
- Very stateful multi-pass logic: relocation counting, local/global GOT refcounts, low-bit tagging of GOT offsets, and `last_iplt_index` make ordering bugs easy.
- Relaxation mutates relocs, contents, symbol values, and section sizes in place; cross-section `%pcrel_hi/%pcrel_lo` and delete-reloc handling are particularly fragile.
- Attribute merging uses file-scope mutable lists (`in_subsets`, `out_subsets`, `merged_subsets`), which is simple but not reentrant.
- Many policy decisions are hidden in macros, so behavior changes can be hard to reason about or test locally.

Study notes:
- Read this file by feature slice, not linearly: PLT/GOT/TLS/IFUNC first, then relocation application, then relaxation, then attributes/properties.
- For relocation debugging, focus on `perform_relocation`, `riscv_elf_relocate_section`, and the `%pcrel_*` record/resolve helpers.
- For loader-visible ABI behavior, inspect PLT/GOT emission, copy reloc handling, TLS GOT init, and GNU property driven PLT selection.

## `sources/binutils-gdb/bfd/elfxx-aarch64.c`
Purpose: shared AArch64 ELF backend utilities used by the 32/64-bit backends. This file is narrower than the RISC-V backend here: it mainly provides relocation bitfield encoding/resolution helpers, core-note parsing/writing, GNU property handling, and Object Attributes v2 merging/translation.

Important symbols/configuration:
- Relocation encoding helpers (`_bfd_aarch64_decode_adrp_imm`, `_bfd_aarch64_reencode_adr_imm`, `reencode_*`) and overflow checks (`aarch64_unsigned_overflow`, `aarch64_signed_overflow`) support instruction patching.
- `_bfd_aarch64_elf_put_addend` is the central “write relocated immediate/data back” routine; it dispatches by `bfd_reloc_code_real_type` and understands AArch64 instruction formats.
- `_bfd_aarch64_elf_resolve_relocation` computes relocation values before insertion, including PC-relative, GOT-page, MOVW group, and TLS/TLSDESC cases. Weak undefined TLS is explicitly warned as implementation-defined.
- GNU property flow centers on `GNU_PROPERTY_AARCH64_FEATURE_1_AND` and the BTI/PAC/GCS bits. Key functions: `_bfd_aarch64_elf_parse_gnu_properties`, `_bfd_aarch64_elf_merge_gnu_properties`, `_bfd_aarch64_elf_link_setup_gnu_properties`, `_bfd_aarch64_elf_link_fixup_gnu_properties`.
- Object Attributes v2 support maps `aeabi_feature_and_bits` and `aeabi_pauthabi` into backend data, with translation both directions between OA v2 and GNU properties.

Dependencies/integration:
- Uses generic ELF property/object-attribute machinery (`elf_property`, `elf_property_list`, `obj_attr_*` helpers) plus AArch64 backend tdata from `elfxx-aarch64.h`.
- The BTI/GCS reporting path depends on output-side policy stored in `elf_aarch64_tdata(info->output_bfd)->sw_protections`.
- Dynamic-object compatibility checks are limited to GNU property inspection; object attributes are handled in a separate setup pass.

Risks:
- Relocation handling is table-like but still hand-coded per relocation kind; missing a case or wrong shift/mask silently corrupts instructions.
- GNU property/object-attribute dual representation adds merge complexity and duplicated policy paths.
- PAuthABI support is intentionally partial: linker recognizes and rejects unsupported schemas rather than implementing them.
- Issue throttling (`GNU_PROPERTY_ISSUES_MAX`) avoids noise but can hide the full set of offending inputs unless the summary is noticed.

Study notes:
- Start with `_bfd_aarch64_elf_put_addend` and `_bfd_aarch64_elf_resolve_relocation`; together they explain most relocation semantics exposed here.
- Then read GNU property setup/merge/reporting as one block; the file is effectively the policy bridge for BTI/PAC/GCS markings.
- Compare OA v2 translation helpers with GNU property helpers to understand backward-compatibility strategy.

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
