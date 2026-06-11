# Research: sources/bpf-next/fs/nls/mac-celtic.c

Source group: `group-003625-88b430ffa21e`
Grouped report: `Docs/researches/groups/group-003625-88b430ffa21e_research.md`

## `sources/bpf-next/fs/nls/mac-celtic.c`
- Purpose: generated NLS module for the `macceltic` charset, providing byte↔Unicode translation tables for exact mappings only.
- Important symbols/configuration: `charset2uni[256]`; sparse reverse maps in `page_uni2charset`; `uni2char()` and `char2uni()`; registered `struct nls_table table = { .charset = "macceltic", ... }`.
- Dependencies: `linux/nls.h` registration API via `register_nls()`/`unregister_nls()`, plus standard module init/exit hooks.
- Integration role: selected by `CONFIG_NLS_MAC_CELTIC` and exposed to filesystems that ask the NLS layer for `"macceltic"`.
- Risks: reverse mapping is sparse and exact-only, so unmapped Unicode returns `-EINVAL`; `char2uni()` treats any byte mapping to `0x0000` as invalid, effectively rejecting NUL as data; `charset2lower`/`charset2upper` are sentinel-filled rather than explicit case maps.
- Study notes: the module is mostly data; focus on the table structure and error behavior, not the individual code point entries unless debugging a specific filename conversion.
