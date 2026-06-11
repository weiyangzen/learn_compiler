# Research: sources/binutils-gdb/bfd/elfxx-aarch64.c

Source group: `group-000133-d7bd353441c9`
Grouped report: `Docs/researches/groups/group-000133-d7bd353441c9_research.md`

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
