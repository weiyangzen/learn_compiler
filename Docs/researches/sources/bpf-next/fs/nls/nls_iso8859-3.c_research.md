# Research: sources/bpf-next/fs/nls/nls_iso8859-3.c

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/nls/nls_iso8859-3.c`
Provides `iso8859-3` (Esperanto/Galician/Maltese/Turkish-era Latin 3) translation using static tables. Important configuration is the presence of intentional holes in `charset2uni` (`0x0000` entries) and sparse reverse pages `page00/page01/page02`, reflecting undefined positions in the charset. Integration mirrors other single-byte NLS modules. Risks/study notes: undefined slots are surfaced as `-EINVAL` in both directions, so callers cannot distinguish “real NUL” from unmapped; casing tables include byte-level special cases such as dotted/dotless-I behavior encoded in the charset rather than Unicode-wide logic.
