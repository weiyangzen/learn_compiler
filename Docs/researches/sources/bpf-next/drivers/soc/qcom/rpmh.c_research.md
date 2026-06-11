# Research: sources/bpf-next/drivers/soc/qcom/rpmh.c

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/rpmh.c`
- Purpose: higher-level RPMh client library implementing request caching, synchronous/asynchronous writes, batch handling, and sleep/wake flush logic.
- Important symbols/configuration: `DEFINE_RPMH_MSG_ONSTACK` creates stack-backed request wrappers; cache structures are `cache_req` and `batch_cache_req`. Public APIs are `rpmh_write_async`, `rpmh_write`, `rpmh_write_batch`, and `rpmh_invalidate`; `rpmh_flush()` is internal-exported to the controller side.
- Dependencies: `rpmh-internal.h`, completion/wait primitives, linked-list caches, and controller callbacks in `rpmh-rsc.c`.
- Integration role: consumer-facing abstraction over RPMh. It remembers sleep/wake votes, sends active votes immediately, and emits consolidated sleep/wake programming when the controller flushes.
- Risks: cache correctness depends on address uniqueness and `UINT_MAX` sentinel handling. Batch sleep/wake requests bypass per-address cache deduplication and live in a separate list, so callers must understand flush/invalidate semantics. Active batch timeout after partial send can leave in-flight completions targeting freed stack memory if late completions arrive, which the warning comments acknowledge.
- Study notes: wake requests are considered “complete” during flush (`wait_for_compl=true` only for wake in `send_single()`), reflecting hardware semantics. Dirty tracking only becomes meaningful once both sleep and wake values exist for a resource.
