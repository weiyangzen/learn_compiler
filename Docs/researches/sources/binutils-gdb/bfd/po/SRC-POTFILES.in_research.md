# Research: sources/binutils-gdb/bfd/po/SRC-POTFILES.in

Source group: `group-000146-9b659a0250ae`
Grouped report: `Docs/researches/groups/group-000146-9b659a0250ae_research.md`

## `sources/binutils-gdb/bfd/po/SRC-POTFILES.in`

- Purpose: master gettext extraction manifest for checked-in BFD sources containing translatable strings.
- Important symbols/configuration: exhaustive path list spanning object formats, CPU backends, ELF/COFF/Mach-O/PE implementations, support code, and headers like `peicode.h`, `plugin.c`, and `plugin.h`.
- Dependencies: gettext extraction tooling and the source-tree layout. The manifest assumes paths relative to the `bfd` source directory.
- Integration role: localization infrastructure uses this file to build message catalogs from BFD’s source diagnostics and status text. Because headers like `peicode.h` are included, translatable strings embedded in macro-generated backend code are still captured.
- Risks: coverage drift is the main issue. Missing entries mean untranslated diagnostics; obsolete entries can fail extraction or add maintenance noise. Because this list is large and manually maintained, regressions are easy when new backends or files are added.
- Study notes: this file is a map of message-bearing source, and it also gives a rough inventory of backend surface area. It is useful for locating where user-visible diagnostics originate.
