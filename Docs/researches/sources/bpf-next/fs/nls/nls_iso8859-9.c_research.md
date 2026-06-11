# Research: sources/bpf-next/fs/nls/nls_iso8859-9.c

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/nls/nls_iso8859-9.c`
Implements `iso8859-9` (Turkish/Latin 5), essentially Latin-1 with Turkish additions like `Ğ/ğ`, `İ/ı`, `Ş/ş`. Important symbols are the mostly dense `page00` reverse map and small `page01` extensions for those Turkish letters. Integration is the usual one-byte NLS table registration. Risks/study notes: dotted/dotless-I behavior is only captured at the byte table level; exact mappings only; NUL is again not encodable/decodable as a valid character through the API.
