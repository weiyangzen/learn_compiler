# Research: sources/bpf-next/fs/nls/mac-croatian.c

Source group: `group-003625-88b430ffa21e`
Grouped report: `Docs/researches/groups/group-003625-88b430ffa21e_research.md`

## `sources/bpf-next/fs/nls/mac-croatian.c`
- Purpose: generated NLS module for the `maccroatian` charset.
- Important symbols/configuration: same conversion helpers and `nls_table` pattern; notable table coverage includes extended Latin/Croatian characters and a private-use `U+F8FF` mapping via `pagef8`.
- Dependencies: NLS core plus module boilerplate.
- Integration role: built by `CONFIG_NLS_MAC_CROATIAN`; used when filesystems need the Mac Croatian codepage for filename translation.
- Risks: presence of a private-use Unicode mapping (`U+F8FF`) makes round-trip behavior Apple-specific; missing Unicode entries still return `-EINVAL`; case tables again contain only sentinel values in visible source.
- Study notes: `pagef8` is the standout difference from the other Mac modules shown here and is worth remembering if Apple-logo/private-use characters appear in test data.
