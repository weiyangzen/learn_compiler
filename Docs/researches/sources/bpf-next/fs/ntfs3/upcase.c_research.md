# Research: sources/bpf-next/fs/ntfs3/upcase.c

Source group: `group-003637-db64a674b0af`
Grouped report: `Docs/researches/groups/group-003637-db64a674b0af_research.md`

## `sources/bpf-next/fs/ntfs3/upcase.c`
- Purpose: NTFS name comparison and hashing helpers using the on-disk upcase table.
- Important symbols/functions: `upcase_unicode_char()` fast-paths ASCII `a-z` then uses the upcase table; `ntfs_cmp_names()` compares little-endian UTF-16 names; `ntfs_cmp_names_cpu()` compares CPU-endian to little-endian; `ntfs_names_hash()` feeds folded characters into `partial_name_hash()`.
- Dependencies/integration: used by directory lookup, dcache hashing, and attribute ordering logic such as `compare_attr()` in `record.c`.
- Risks and study notes: the `bothcase` path deliberately prefers exact match and only falls back to folded comparison on mismatch, so ordering semantics are subtle; behavior depends on a valid upcase table being loaded into `sbi->upcase`.
