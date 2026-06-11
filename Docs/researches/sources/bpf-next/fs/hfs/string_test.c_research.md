# Research: sources/bpf-next/fs/hfs/string_test.c

Source group: `group-003591-ef9240c0ac21`
Grouped report: `Docs/researches/groups/group-003591-ef9240c0ac21_research.md`

## `sources/bpf-next/fs/hfs/string_test.c`
- Purpose: KUnit coverage for HFS string helpers.
- Important symbols: `hfs_strcmp_test()`, `hfs_hash_dentry_test()`, and `hfs_compare_dentry_test()` validate equality, inequality, case folding, hash stability, empty names, and `HFS_NAMELEN` truncation behavior.
- Dependencies/integration: includes `hfs_fs.h`, uses `struct qstr`/`struct dentry`, and imports the KUnit-only symbol namespace.
- Risks/study notes: tests cover API-level behavior but not the full `caseorder` table or catalog integration. The boundary case asserting truncated long-name comparison is especially relevant to dcache and name-mangling semantics.
