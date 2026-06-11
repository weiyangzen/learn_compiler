# Research: sources/bpf-next/fs/nls/nls_cp1255.c

Source group: `group-003626-fce60c3467a1`
Grouped report: `Docs/researches/groups/group-003626-fce60c3467a1_research.md`

## `sources/bpf-next/fs/nls/nls_cp1255.c`
Purpose: Hebrew NLS module for Windows CP1255, also aliased as `"iso8859-8"`.

Important symbols/configuration: `charset2uni` covers Windows punctuation, Hebrew points/niqqud (`U+05B0` etc.), Hebrew letters (`U+05D0`–`U+05EA`), Hebrew presentation punctuation (`U+05F0`–`U+05F4`), and `U+20AA` for the shekel sign. Reverse lookup uses `page00`, `page01`, `page02`, `page05`, `page20`, and `page21`. `table.alias = "iso8859-8"` plus `MODULE_ALIAS_NLS(iso8859-8)` makes alias-based loading explicit.

Dependencies/integration: standard NLS module registration, but with extra alias integration so `load_nls("iso8859-8")` can resolve to this module.

Risks: aliasing CP1255 to ISO-8859-8 is convenient but not semantically identical for all bytes; the module exposes a combined behavior and callers need to know they are not getting a strict isolated ISO-8859-8 table. Many `charset2lower`/`charset2upper` entries in the Hebrew range are identity or zero because Hebrew has no uppercase/lowercase distinction; consumers must not assume Latin-like case semantics. Same zero-sentinel caveat applies for NUL and unmapped codepoints.

Study notes: `page05` is the core reverse page for Hebrew. This file is also the clearest example in the subset of charset aliasing being first-class in the `nls_table` and module metadata.
