# Research: sources/binutils-gdb/gas/po/POTFILES.in

Source group: `group-000211-0b5a76daeb49`
Grouped report: `Docs/researches/groups/group-000211-0b5a76daeb49_research.md`

## `sources/binutils-gdb/gas/po/POTFILES.in`
- Purpose: gettext extraction manifest listing source files whose translatable strings should populate GAS’s message catalog template.
- Contents: broad coverage of core GAS modules, target backends, object-format support, diagnostics, macro/listing/read paths, and newer features like SCFI/SFrame.
- Integration role: build/i18n tooling uses this to drive `xgettext` or equivalent extraction; inclusion of headers (`*.h`) indicates translatable strings/macros may live there too.
- Relevance to this subset: confirms files like `listing.h`, `macro.c`, `messages.c`, `read.c`, `remap.c`, and `sb.c` are part of the translation surface.
- Risks/study notes: if a source file with `_()` strings is omitted, translations silently drift incomplete; ordering is not semantic for runtime, but it matters for maintenance/auditing.
