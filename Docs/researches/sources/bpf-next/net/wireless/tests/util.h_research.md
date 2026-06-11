# Research: sources/bpf-next/net/wireless/tests/util.h

Source group: `group-004156-e15b43faea1e`
Grouped report: `Docs/researches/groups/group-004156-e15b43faea1e_research.md`

## `sources/bpf-next/net/wireless/tests/util.h`
- Purpose: shared test helpers and fixture definitions for cfg80211 KUnit tests.
- Important symbols/config: `channels_2ghz[]`, `struct t_wiphy_priv`, `T_WIPHY` resource macro, `t_wiphy_ctx()`, and `t_skb_remove_member()` for in-place skb structure surgery.
- Dependencies/integration: consumed by `tests/scan.c` and `tests/util.c`; assumes kernel helpers like `offsetofend`, `skb_trim`, and `kunit_alloc_resource`.
- Risks/study notes: `t_skb_remove_member()` is a compact but tricky memmove-based helper; tests using it implicitly depend on packed layout assumptions of the edited structure tail.
