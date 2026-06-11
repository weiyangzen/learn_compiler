# Research: sources/bcc/src/cc/exported_files.h

Source group: `group-000073-8fa11a25c3da`
Grouped report: `Docs/researches/groups/group-000073-8fa11a25c3da_research.md`

## `sources/bcc/src/cc/exported_files.h`
Purpose: declares the `ExportedFiles` holder used to expose embedded header/footer maps. Important symbols are the two static maps and trivial accessors `headers()` and `footers()`. Dependencies are only `<map>` and `<string>`. Integration role: shared interface between embedded-file definition and `ClangLoader`. Risk is low; the main constraint is static initialization order staying local to this translation unit design.
