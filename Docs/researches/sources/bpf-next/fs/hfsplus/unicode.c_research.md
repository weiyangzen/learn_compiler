# Research: sources/bpf-next/fs/hfsplus/unicode.c

Source group: `group-003592-b8f080ba6191`
Grouped report: `Docs/researches/groups/group-003592-b8f080ba6191_research.md`

## `sources/bpf-next/fs/hfsplus/unicode.c`
- Implements HFS+ Unicode semantics: case-folded/raw compare, HFS+ <-> Linux name conversion, decomposition/composition, dentry hashing, and dentry comparison.
- Important symbols: `hfsplus_strcasecmp()`, `hfsplus_strcmp()`, `hfsplus_uni2asc_str()`, `hfsplus_uni2asc_xattr_str()`, `hfsplus_asc2uni()`, `hfsplus_hash_dentry()`, `hfsplus_compare_dentry()`, plus helpers for Hangul handling and compatibility remapping (`/` <-> `:`, `0` <-> `U+2400`).
- Dependencies/integration: depends on `hfsplus_*_table[]`, `struct nls_table` callbacks, superblock flags `HFSPLUS_SB_NODECOMPOSE` and `HFSPLUS_SB_CASEFOLD`, and is wired into dentry ops and catalog key/name processing.
- Risks/study notes: many paths clamp overlong on-disk string lengths and keep going with `pr_err`; conversion behavior is highly flag-dependent and easy to misread because `NODECOMPOSE` disables normalization; `uni2char/char2uni` failures degrade to `'?'` in some paths; `hfsplus_compare_dentry()` returns lexical `-1/0/1`, which is fine for its internal ordering logic but worth remembering when tracing VFS use.
