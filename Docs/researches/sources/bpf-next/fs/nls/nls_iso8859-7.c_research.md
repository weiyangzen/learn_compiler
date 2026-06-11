# Research: sources/bpf-next/fs/nls/nls_iso8859-7.c

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/nls/nls_iso8859-7.c`
Generated `iso8859-7` (Modern Greek) module with Greek forward tables, reverse pages `page00/page02/page03/page20`, and byte case tables. Purpose is exact one-byte Greek translation for filesystem NLS consumers. Important symbols include the sparse handling of punctuation/tonos in `page02/page20` and Greek alphabet ranges in `page03`. Risks/study notes: several undefined positions are represented as zeros; casing tables encode Greek byte-case behavior, including accented letters, but are not full Unicode normalization/casing logic.
