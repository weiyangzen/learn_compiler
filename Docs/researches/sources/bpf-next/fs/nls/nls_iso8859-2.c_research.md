# Research: sources/bpf-next/fs/nls/nls_iso8859-2.c

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/nls/nls_iso8859-2.c`
Generated `iso8859-2` (Central European/Slavic) charset support with `charset2uni`, sparse reverse pages `page00/page01/page02`, and byte case-fold tables. The main symbols are the generic single-byte `uni2char()`/`char2uni()` helpers and the registered `table`. Its role is filesystem charset conversion for Latin-2 encoded names/data. Risks/study notes: it is exact-match-only and uses dense page tables for reverse lookup; many diacritics/caron/ogonek mappings sit outside `page00`, and the usual API quirk applies where Unicode NUL and byte `0x00` are treated as invalid.
