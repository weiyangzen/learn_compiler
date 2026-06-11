# Research: sources/binutils-gdb/binutils/elfedit.c

Source group: `group-000158-50a33aec1af6`
Grouped report: `Docs/researches/groups/group-000158-50a33aec1af6_research.md`

## `sources/binutils-gdb/binutils/elfedit.c`
- Purpose: command-line editor for selected ELF header fields, with optional GNU property note rewriting for x86/x86-64 binaries.
- Important symbols/config: global input/output filters for machine/type/OSABI/ABIVERSION; `elf_class`, `get_file_header`, `update_elf_header`, `process_archive`, `process_object`; under `HAVE_MMAP`, `update_gnu_property` and `elf_x86_feature`.
- Dependencies: BFD/ELF internal headers, `elfcomm.h` byte helpers, `bucomm.h`, `getopt_long`, filesystem/stat/mmap APIs, archive helpers from `elfcomm`.
- Integration role: edits both standalone ELF files and ELF objects stored in normal or thin archives; uses `byte_get`/`byte_put` selected from `EI_DATA` to rewrite headers in-place.
- Risks: only a small set of machine/type strings is supported; `update_elf_header` returns early if `output_elf_machine` already matches current `e_machine`, so pure type/OSABI/ABIVERSION changes depend on that guard not short-circuiting incorrectly; note parsing in `update_gnu_property` is bounds-checked but intricate and alignment-sensitive.
- Study notes: archive processing distinguishes external thin members vs nested archive proxies; x86 feature updates only touch `GNU_PROPERTY_X86_FEATURE_1_AND` notes in `PT_NOTE` segments of `ET_EXEC`/`ET_DYN` files.
