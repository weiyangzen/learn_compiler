# Research: sources/bpf-next/fs/nls/nls_koi8-ru.c

Source group: `group-003628-4bc827c7f97e`
Grouped report: `Docs/researches/groups/group-003628-4bc827c7f97e_research.md`

## `sources/bpf-next/fs/nls/nls_koi8-ru.c`
A thin compatibility layer for `koi8-ru` built on top of `koi8-u`, loaded into `p_nls` at init. Purpose is to override only the two character differences between the encodings inside `uni2char()` and `char2uni()`, while inheriting `charset2upper/lower` and all other mappings from `koi8-u`. Integration depends entirely on successful `load_nls("koi8-u")`. Risks/study notes: the bitmask tests in `uni2char()`/`char2uni()` are micro-optimized and non-obvious; `uni2char()` returns `0` for two box-drawing characters instead of a standard negative errno, which is a notable semantic oddity to revisit if debugging callers.
