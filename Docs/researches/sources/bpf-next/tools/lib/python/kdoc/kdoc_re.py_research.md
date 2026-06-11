# Research: sources/bpf-next/tools/lib/python/kdoc/kdoc_re.py

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/python/kdoc/kdoc_re.py`
Purpose: thin regex wrapper that centralizes compilation, optional caching, and “last match” storage for kernel-doc parsing. Important symbols: global `re_cache`, `KernRe.__add__()` for pattern composition, and methods mirroring `re` operations (`match/search/findall/split/sub/group`). Dependencies/integration: used pervasively by the parser and transform layers to make regex stateful and easier to port from older Perl logic. Risks/study notes: cache key is only the pattern string, not flags, so compiling the same text with different flags can reuse the wrong compiled regex; `group()`/`groups()` are only valid after a successful prior match/search on the same instance.
