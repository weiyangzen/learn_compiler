# Research: sources/bpf-next/fs/nls/nls_iso8859-1.c

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/nls/nls_iso8859-1.c`
A generated single-byte charset module for `iso8859-1`, with direct `charset2uni[256]`, reverse `page00`, and ASCII/Latin-1 case tables. `uni2char()` indexes `page_uni2charset[ch]` and emits one byte; `char2uni()` does a direct table lookup and returns the byte length `1`; `table` registers the mapping plus `charset2lower/upper`. Dependencies are minimal: standard NLS module hooks only. Integration role is the canonical Latin-1 adapter for filesystems using kernel NLS. Risk/study note: reverse maps use `0` as “unmapped”, so Unicode `U+0000` cannot be encoded, and `char2uni()` also treats `0x0000` as invalid, making byte `0x00` non-round-trippable under this API convention.
