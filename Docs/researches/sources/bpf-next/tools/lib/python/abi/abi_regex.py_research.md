# Research: sources/bpf-next/tools/lib/python/abi/abi_regex.py

Source group: `group-004429-a2d10ebf960b`
Grouped report: `Docs/researches/groups/group-004429-a2d10ebf960b_research.md`

## `sources/bpf-next/tools/lib/python/abi/abi_regex.py`
Extends `AbiParser` by converting `/sys...` ABI “What” entries into searchable regexes and grouping them by suffix-like subkeys to reduce search cost. Important symbols are `re_whats`, `regex_append()`, `get_regexes()`, and optional `search_string`; risk is regex over/under-matching from heuristic rewrites and subgroup selection, especially for wildcard-heavy ABI names.
