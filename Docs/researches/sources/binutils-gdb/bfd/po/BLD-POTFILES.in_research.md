# Research: sources/binutils-gdb/bfd/po/BLD-POTFILES.in

Source group: `group-000146-9b659a0250ae`
Grouped report: `Docs/researches/groups/group-000146-9b659a0250ae_research.md`

## `sources/binutils-gdb/bfd/po/BLD-POTFILES.in`

- Purpose: gettext extraction manifest for generated/build-time BFD sources whose translatable strings should be included in the `.pot` catalog.
- Important symbols/configuration: plain newline-delimited file list including generated PE/ELF sources such as `peigen.c`, `pepigen.c`, `pex64igen.c`, and `pe-*-igen.c`, plus `bfdver.h` and `targmatch.h`.
- Dependencies: gettext/po tooling during the localization build; the listed files must exist in the build tree when message extraction runs.
- Integration role: complements `SRC-POTFILES.in` by covering files produced or staged during the build rather than only checked-in source files. This ensures runtime/backend diagnostics from generated code are translatable.
- Risks: if generated files change names or new generated sources gain user-facing strings but are not listed here, translations will silently miss those messages. Conversely, stale entries can break extraction or produce noisy tooling failures.
- Study notes: this is configuration, not executable code. Its significance is in localization coverage for backend diagnostics, especially generated PE-family code.
