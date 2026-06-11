# Research: sources/elfutils/backends/x86_corenote.c

Source group: `group-004705-8274f628001c`
Grouped report: `Docs/researches/groups/group-004705-8274f628001c_research.md`

## `sources/elfutils/backends/x86_corenote.c`
- Purpose: Shared helper for x86-family extra core notes, currently `NT_386_IOPERM`.
- Key symbols: `EXTRA_NOTES_IOPERM` macro expands a switch case; `ioperm_info` validates descriptor size is word-aligned and exposes one `Ebl_Core_Item` named `"ioperm"` with binary format `'b'`.
- Dependencies/integration/risks: Included into x86-family core-note templates before `linux-core-note.c` expansion. Integration role is augmenting note parsing with non-register payloads. Risk is macro-based control-flow injection, which obscures where the note is actually handled.
