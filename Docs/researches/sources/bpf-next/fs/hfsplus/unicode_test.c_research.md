# Research: sources/bpf-next/fs/hfsplus/unicode_test.c

Source group: `group-003592-b8f080ba6191`
Grouped report: `Docs/researches/groups/group-003592-b8f080ba6191_research.md`

## `sources/bpf-next/fs/hfsplus/unicode_test.c`
- KUnit suite covering Unicode string compare, conversion, hashing, and dentry comparison behaviors with mocked `super_block`/`nls_table` environments.
- Important symbols: fixture helpers (`setup_mock_str_env()`, `setup_mock_sb()`, `test_uni2char()`, `test_char2uni()`), broad test groups for `hfsplus_strcasecmp/strcmp`, `hfsplus_uni2asc`, `hfsplus_asc2uni`, `hfsplus_hash_dentry`, and `hfsplus_compare_dentry`.
- Dependencies/integration: directly exercises exported-for-KUnit functions from `unicode.c`; uses `MODULE_IMPORT_NS("EXPORTED_FOR_KUNIT_TESTING")`, mock superblock flags, and simple ASCII-centric NLS stubs.
- Risks/study notes: coverage is good for flag behavior, length bounds, colon/slash mapping, and ASCII paths, but limited for real multibyte NLS behavior and most non-ASCII normalization tables. Some comments are slightly misleading, e.g. “no decomposition” while the setup clears `HFSPLUS_SB_NODECOMPOSE`, which in implementation actually enables decomposition.
