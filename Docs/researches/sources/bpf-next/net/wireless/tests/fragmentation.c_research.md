# Research: sources/bpf-next/net/wireless/tests/fragmentation.c

Source group: `group-004156-e15b43faea1e`
Grouped report: `Docs/researches/groups/group-004156-e15b43faea1e_research.md`

## `sources/bpf-next/net/wireless/tests/fragmentation.c`
- Purpose: KUnit tests for `cfg80211_defragment_element()`.
- Important symbols/config: four cases validate extension-element defragmentation, fragment stopping rules, multi-fragment assembly, and end-of-buffer behavior.
- Dependencies/integration: uses raw synthetic IE byte arrays and `for_each_element()` to verify parser-visible structure.
- Risks/study notes: tests emphasize the rule that only 255-byte segments continue fragmentation and that trailing unrelated fragments must be ignored; they do not cover error returns like `-ENOSPC`/`-EINVAL`.
