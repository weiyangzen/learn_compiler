# Research: sources/bpf-next/include/linux/export-internal.h

Source group: `group-003755-b76eda84cea8`
Grouped report: `Docs/researches/groups/group-003755-b76eda84cea8_research.md`

## `sources/bpf-next/include/linux/export-internal.h`
Internal assembler macros used by modpost-generated C. It defines arch-dependent relocation/reference encoding (`__KSYM_REF`, `__KSYM_ALIGN`), symbol-table/string emission via `__KSYMTAB`, CRC emission, and per-symbol flag emission. Dependencies are limited to compiler/types, but this header is tightly coupled to module loader/linker expectations and `CONFIG_HAVE_ARCH_PREL32_RELOCATIONS`. Integration role is binary-tooling support for exported symbol metadata sections. Risk is extremely layout/toolchain sensitive: section names, alignment, and relocation style must match modpost and module loader parsing exactly.
