# Research: sources/bpf-next/fs/nls/nls_iso8859-4.c

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/nls/nls_iso8859-4.c`
Implements `iso8859-4` (old Baltic) with generated forward/reverse mapping tables and bytewise case transforms. Key symbols are `charset2uni`, `page00/page01/page02`, `page_uni2charset`, and the usual `table` registration glue. Integration role is standard kernel NLS conversion for this legacy Baltic charset. Risks/study notes: reverse mapping is exact and sparse; `char2uni()` rejects `0x00` because the forward table maps it to `0x0000`; the case tables are limited to charset bytes and not locale-aware.
