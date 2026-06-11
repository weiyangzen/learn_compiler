# Research: sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_def.h

Source group: `group-002920-d1d2cc71e9db`
Grouped report: `Docs/researches/groups/group-002920-d1d2cc71e9db_research.md`

## `sources/bpf-next/drivers/net/wireless/zydas/zd1211rw/zd_def.h`
- Purpose: shared low-level definitions: `zd_addr_t`, debug logging wrappers, debug-only assertions, and debug-only memory poisoning.
- Important symbols: `dev_dbg_f*` macros, `ZD_ASSERT()`, `ZD_MEMCLEAR()`.
- Dependencies/integration: used broadly across the Zydas driver to keep debug output uniform and to make lock/state assumptions explicit in `DEBUG` builds.
- Risks: `ZD_ASSERT()` and `ZD_MEMCLEAR()` disappear in non-`DEBUG` builds, so they are diagnostics only; logic must not rely on them for correctness.
- Study notes: `dev_dbg_f()` prefixes logs with `__func__`, which makes trace reading easier when following long init or reset sequences.
