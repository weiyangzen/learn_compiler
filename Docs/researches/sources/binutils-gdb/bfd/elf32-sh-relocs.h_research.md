# Research: sources/binutils-gdb/bfd/elf32-sh-relocs.h

Source group: `group-000116-f54c1c73f03d`
Grouped report: `Docs/researches/groups/group-000116-f54c1c73f03d_research.md`

## `sources/binutils-gdb/bfd/elf32-sh-relocs.h`
- Purpose: relocation `HOWTO` table fragment for 32-bit SH ELF. It is data, not executable control flow: each `HOWTO` or `EMPTY_HOWTO` entry defines relocation encoding, overflow policy, partial-inplace behavior, and handler choice for one relocation number.
- Important contents: base SH relocations (`R_SH_DIR32`, `R_SH_REL32`, branch forms like `R_SH_DIR8WPN`, `R_SH_IND12W`), GNU C++ metadata relocations (`R_SH_GNU_VTINHERIT`, `R_SH_GNU_VTENTRY`), relaxation-only extensions (`R_SH_SWITCH*`, `R_SH_USES`, `R_SH_COUNT`, `R_SH_ALIGN`, `R_SH_CODE`, `R_SH_DATA`, `R_SH_LABEL`), SHC-only legacy entries, TLS relocations (`R_SH_TLS_*`), classic dynamic-linking entries (`R_SH_GOT32`, `R_SH_PLT32`, `R_SH_COPY`, `R_SH_GLOB_DAT`, `R_SH_JMP_SLOT`, `R_SH_RELATIVE`, `R_SH_GOTOFF`, `R_SH_GOTPC`, `R_SH_GOTPLT32`), and FDPIC/function-descriptor relocations near the end.
- Dependencies: assumes surrounding compilation context provides macros/functions such as `HOWTO`, `EMPTY_HOWTO`, `SH_PARTIAL32`, `SH_SRC_MASK32`, `SH_ELF_RELOC`, `sh_elf_ignore_reloc`, `_bfd_elf_rel_vtable_reloc_fn`, and `bfd_elf_generic_reloc`.
- Integration role: this header is intended to be included into a backend source file to populate that backend’s relocation table. The comments show linker policy, especially that many GNU extension relocations are consumed by relaxation rather than final relocation processing.
- Risks: sparse numbering is handled with many `EMPTY_HOWTO` slots, so consumers must index by raw relocation number correctly. Several entries intentionally use `NULL` special handlers or non-partial relocations because relaxation/final-link semantics are delicate. Comments also note semantics that are only partially implemented or toolchain-specific, such as GBR-relative forms and SHC-only support.
- Study notes: the key value is understanding categories rather than memorizing every entry. Compare `pc_relative`, `partial_inplace`, masks, and handler choice to see which relocations are resolved generically, which are ignored until relaxation, and which encode ABI/runtime linker behavior.
