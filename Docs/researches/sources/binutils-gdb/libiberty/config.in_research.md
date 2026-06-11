# Research: sources/binutils-gdb/libiberty/config.in

Source group: `group-000521-5a453b336f7a`
Grouped report: `Docs/researches/groups/group-000521-5a453b336f7a_research.md`

## `sources/binutils-gdb/libiberty/config.in`
- Purpose: `autoheader` template for generated `config.h`.
- Important configuration surface:
  - Feature presence macros (`HAVE_*`) for libc functions/headers.
  - Declaration-availability macros (`HAVE_DECL_*`, `NEED_DECLARATION_*`).
  - ABI/platform properties (`SIZEOF_*`, `WORDS_BIGENDIAN`, `intptr_t`, `uintptr_t`, `STACK_DIRECTION`).
  - Portability toggles for large files and feature-test macros (`_GNU_SOURCE`, `_FILE_OFFSET_BITS`, etc.).
  - Cray/alloca support macro `CRAY_STACKSEG_END`.
- Dependencies/configuration: populated by `configure` using macros from `acinclude.m4`, `aclocal.m4`, and included shared M4 files.
- Integration role: compile-time contract for nearly every libiberty source file in this subset; determines whether compatibility sources are compiled and how they behave.
- Risks:
  - Template only; values are unresolved until configure generates `config.h`.
  - Many replacement functions depend on the accuracy of these probes, especially declaration checks and `STACK_DIRECTION`.
- Study notes: best used as the inventory of portability decisions libiberty expects configure to make.
