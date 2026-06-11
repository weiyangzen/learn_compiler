# Research: sources/binutils-gdb/gold/po/POTFILES.in

Source group: `group-000440-15220b84a3bb`
Grouped report: `Docs/researches/groups/group-000440-15220b84a3bb_research.md`

## `sources/binutils-gdb/gold/po/POTFILES.in`

- **Purpose:** gettext input manifest listing gold source files whose translatable strings should be extracted into the POT catalog.
- **Important symbols/configuration:** Plain path list; includes the files in this work item (`output.h`, `parameters.cc/.h`, `plugin.cc/.h`) among many others. No code, but it is build/localization configuration.
- **Dependencies:** Consumed by gettext/po tooling rather than the linker binary itself. It implicitly depends on `_()`-wrapped strings being present in the listed files.
- **Integration role:** Keeps message extraction in sync with source layout so diagnostics/help/mapfile labels added in these files enter translation workflows.
- **Risks:** If a source file with translatable strings is omitted, messages stop appearing in catalogs. If stale paths remain, tooling may warn or fail depending on build setup.
- **Study notes:** Useful when touching user-facing strings in gold: check whether the file is already listed here before expecting localization extraction to pick changes up.
