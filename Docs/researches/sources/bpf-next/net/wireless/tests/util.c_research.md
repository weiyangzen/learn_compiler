# Research: sources/bpf-next/net/wireless/tests/util.c

Source group: `group-004156-e15b43faea1e`
Grouped report: `Docs/researches/groups/group-004156-e15b43faea1e_research.md`

## `sources/bpf-next/net/wireless/tests/util.c`
- Purpose: provides a reusable KUnit fixture that allocates a minimal `wiphy` with configurable ops and 2.4 GHz channel data.
- Important symbols/config: `t_wiphy_init()` allocates `cfg80211_ops`, `wiphy_new_nm()`, and seeds `band_2ghz`; `t_wiphy_exit()` frees the wiphy and ops.
- Dependencies/integration: paired with `util.h` resource macros; intended as the backing fixture for scan/channel tests.
- Risks/study notes: fixture is intentionally minimal, so tests that assume richer band/capability state must populate it manually. Cleanup comments note missing stronger teardown assertions.
