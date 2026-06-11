# Research: sources/bpf-next/fs/nls/mac-cyrillic.c

Source group: `group-003625-88b430ffa21e`
Grouped report: `Docs/researches/groups/group-003625-88b430ffa21e_research.md`

## `sources/bpf-next/fs/nls/mac-cyrillic.c`
- Purpose: generated NLS module for the `maccyrillic` charset, with dense Cyrillic uppercase/lowercase coverage and several regional variants.
- Important symbols/configuration: `charset2uni` maps `0x80..0x9f` and `0xe0..0xfe` into Cyrillic blocks; reverse mapping uses `page04`; `table.charset = "maccyrillic"`.
- Dependencies: Linux NLS registration layer and module hooks.
- Integration role: built by `CONFIG_NLS_MAC_CYRILLIC`; intended for filesystems using Mac Cyrillic filenames.
- Risks: exact mapping only; no visible case-fold data beyond placeholder arrays; Euro is encoded at `0xff`, so callers must rely on this table rather than assume ISO-like placement.
- Study notes: compared with the Latin-based Mac modules, this one is less sparse in its primary script block and is the clearest example of the page-based reverse-map design.
