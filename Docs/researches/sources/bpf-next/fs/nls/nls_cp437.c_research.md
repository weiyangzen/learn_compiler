# Research: sources/bpf-next/fs/nls/nls_cp437.c

Source group: `group-003627-9574364f6445`
Grouped report: `Docs/researches/groups/group-003627-9574364f6445_research.md`

## `sources/bpf-next/fs/nls/nls_cp437.c`
- Purpose: loadable Linux NLS module for DOS codepage 437; generated exact byte<->Unicode mappings plus case-fold tables for filesystem name handling.
- Important symbols: `charset2uni[256]` defines forward decode; `page00/page01/page03/page20/page22/page23/page25` and `page_uni2charset[256]` implement sparse reverse lookup; `charset2lower`/`charset2upper` encode cp437-specific case folding; `table.charset = "cp437"`.
- Dependencies/integration: uses `struct nls_table`, `register_nls()`, `unregister_nls()`, `module_init/exit`; integrates with kernel consumers that request `"cp437"`.
- Risks: `char2uni()` rejects any decoded `0x0000`, so byte `0x00` is treated as invalid rather than U+0000; `uni2char()` treats zero table entries as unmapped, so reverse mappings are intentionally partial/exact-only; `char2uni()` ignores `boundlen`.
- Study notes: coverage includes Latin-1 accents, box-drawing, Greek/math symbols, and DOS graphics; reverse tables are page-sparse, so most Unicode pages are intentionally absent.
