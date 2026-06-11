# Research: sources/bpf-next/include/linux/zswap.h

Source group: `group-003825-38f827e063e7`
Grouped report: `Docs/researches/groups/group-003825-38f827e063e7_research.md`

## `sources/bpf-next/include/linux/zswap.h`
- Purpose: public kernel interface for zswap, the compressed swap cache layer.
- Important symbols/config:
  Global counter `zswap_stored_pages`.
  `struct zswap_lruvec_state` currently tracks `nr_disk_swapins` to penalize overshrinking during reclaim.
  Main hooks: `zswap_store()`, `zswap_load()`, `zswap_invalidate()`, `zswap_swapon()`, `zswap_swapoff()`, `zswap_memcg_offline_cleanup()`, `zswap_folio_swapin()`, `zswap_is_enabled()`, `zswap_never_enabled()`.
- Dependencies: `linux/types.h`, `linux/mm_types.h`, plus forward declarations for `struct lruvec`; relies on `folio`, `mem_cgroup`, `swp_entry_t`, `atomic_long_t`, and `ENOENT` from wider MM/kernel headers.
- Integration role: lets MM and swap paths call into zswap while compiling out cleanly when `CONFIG_ZSWAP` is disabled.
- Risks:
  The disabled-config stubs silently change behavior: store always fails, load returns `-ENOENT`, and enabled queries become constant false/true.
  Callers must tolerate both compiled-in and compiled-out semantics.
  `zswap_lruvec_state` is config-dependent, so consumers must not assume fields exist unconditionally.
- Study notes: the reclaim comment is the key behavioral clue here: zswap feeds back swapin history into shrinker decisions through per-`lruvec` accounting.
