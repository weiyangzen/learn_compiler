# Research: sources/bpf-next/fs/nls/mac-gaelic.c

Source group: `group-003625-88b430ffa21e`
Grouped report: `Docs/researches/groups/group-003625-88b430ffa21e_research.md`

## `sources/bpf-next/fs/nls/mac-gaelic.c`
- Purpose: generated NLS module for the `macgaelic` charset, covering Gaelic/Welsh-oriented extended Latin characters.
- Important symbols/configuration: same core helpers as sibling modules; mapping tables include many `U+1E**` extended Latin code points and `table.charset = "macgaelic"`.
- Dependencies: NLS core registration plus module init/exit.
- Integration role: built by `CONFIG_NLS_MAC_GAELIC`; serves filesystems needing Mac Gaelic filename conversion.
- Risks: like the other tables, conversion is sparse and exact-only; unsupported Unicode returns `-EINVAL`; the case arrays are sentinel-filled, so no explicit case transformation logic is visible here.
- Study notes: this file is another data-heavy variant of the shared `mac-*` template; if comparing modules, the useful differences are the Unicode ranges represented in `page01`, `page1e`, and `page26`.
