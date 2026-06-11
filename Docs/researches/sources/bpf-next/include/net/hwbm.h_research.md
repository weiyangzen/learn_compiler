# Research: sources/bpf-next/include/net/hwbm.h

Source group: `group-003833-7c582fba7fa4`
Grouped report: `Docs/researches/groups/group-003833-7c582fba7fa4_research.md`

## `sources/bpf-next/include/net/hwbm.h`
- Purpose: hardware buffer manager pool interface.
- Important symbols: `struct hwbm_pool` with size/accounting, per-buffer constructor, mutex, and private data; `hwbm_buf_free()`, `hwbm_pool_refill()`, `hwbm_pool_add()`.
- Dependencies/integration: behavior is compiled out behind `CONFIG_HWBM`, replaced by no-op stubs.
- Risks/study notes: call sites must tolerate `-EOPNOTSUPP`-style behavior implicitly via zero-return stubs when the feature is disabled.
