# Research: sources/bpf-next/fs/nls/nls_koi8-r.c

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/nls/nls_koi8-r.c`
Provides `koi8-r` charset support, including box-drawing and Cyrillic mappings. Important data are `charset2uni`, reverse pages spanning `page00/page04/page22/page23/page25`, and case tables that upper/lower-case Cyrillic while leaving graphics intact. Integration role is legacy Russian KOI8 conversion for NLS users. Risks/study notes: reverse mapping for line-drawing/math symbols is scattered across several pages; case tables are byte-level and assume KOI8 layout; as in all these modules, `0` in reverse tables means unmapped.
