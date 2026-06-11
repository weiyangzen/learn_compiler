# Research: sources/bpf-next/fs/nls/nls_koi8-u.c

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/nls/nls_koi8-u.c`
Implements `koi8-u` (Ukrainian) with forward/reverse tables similar to `koi8-r` but differing in several Ukrainian letters and some box-drawing assignments. Important symbols are `charset2uni`, reverse pages `page00/page04/page22/page23/page25`, and the byte case tables. Integration is direct NLS registration and it also serves as the dependency base for `koi8-ru`. Risks/study notes: sparse reverse pages mean only exact mappings are supported; differences from KOI8-R are localized mostly in `page04` and some graphics slots; NUL remains invalid.
