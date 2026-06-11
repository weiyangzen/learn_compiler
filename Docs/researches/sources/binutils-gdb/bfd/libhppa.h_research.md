# Research: sources/binutils-gdb/bfd/libhppa.h

Source group: `group-000140-afe64ddafadb`
Grouped report: `Docs/researches/groups/group-000140-afe64ddafadb_research.md`

## `sources/binutils-gdb/bfd/libhppa.h`
- Internal HP PA-RISC helper header focused on relocation semantics and instruction encoding/decoding support for SOM/PA backends, rather than general BFD object state.
- Important symbols/configuration: architecture enum `pa10/pa11/pa20/pa20w`; relocation selector enums (`R_HPPA_*`, compatibility `e_*` aliases); call addend packing macros `HPPA_R_ARG_RELOC`, `HPPA_R_CONSTANT`, `HPPA_R_ADDEND`; instruction format helpers like `sign_extend`, `low_sign_extend`, `re_assemble_*`, `hppa_field_adjust`, `bfd_hppa_insn2fmt`, and `hppa_rebuild_insn`.
- Integration role: this file is the bit-manipulation toolkit used when applying or synthesizing HPPA relocations. It bridges symbolic relocation selectors and actual instruction-field rewrites, including special handling for wide-mode encodings and selector pairs like `L`/`R`, `LS`/`RS`, `LR`/`RR`.
- Dependencies: only BFD scalar types/macros used in inline helpers (`bfd_vma`, `bfd_signed_vma`, `abort`, `ATTRIBUTE_UNUSED`) and `abfd->arch_info->mach` for format decisions.
- Risks: relocation math is nontrivial and encoded in compact inline arithmetic; wrong selector pairing or wrong instruction format yields silent code corruption; compatibility enums intentionally shadow historical names after `#undef`, so include ordering matters; several helpers `abort()` on unexpected formats/selectors.
- Study notes: this is best read alongside actual HPPA reloc application code. The two key flows are “selector adjustment” (`hppa_field_adjust`) and “instruction rewrite” (`bfd_hppa_insn2fmt` + `hppa_rebuild_insn`).
