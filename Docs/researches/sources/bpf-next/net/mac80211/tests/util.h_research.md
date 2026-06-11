# Research: sources/bpf-next/net/mac80211/tests/util.h

Source group: `group-004096-0a8cff121c31`
Grouped report: `Docs/researches/groups/group-004096-0a8cff121c31_research.md`

## `sources/bpf-next/net/mac80211/tests/util.h`
- Purpose: Public test-fixture header for the mac80211 KUnit helpers implemented in `util.c`.
- Important symbols: `struct t_sdata` packages `sdata`, `wiphy`, embedded `ieee80211_local`, opaque `ctx`, and two `ieee80211_supported_band` instances. `T_SDATA(test)` is a resource-allocation macro wrapping `kunit_alloc_resource(...)`.
- Dependencies: Includes internal mac80211 state definitions via `../ieee80211_i.h`; relies on KUnit resource lifecycle APIs used inside the macro.
- Integration role: Standardizes setup/teardown across tests by making fixture allocation one expression and binding it to KUnit-managed cleanup.
- Risks: The macro hides allocation and assertion side effects; callers need to understand that it returns a managed resource-backed object, not a plain stack or heap allocation.
- Study notes: `ctx` is reserved scratch space for tests but is unused in the visible implementation; the main value here is the shape of the lightweight fake device state that tests can rely on.
