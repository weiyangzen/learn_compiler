# Research: sources/bpf-next/fs/lockd/trace.h

Source group: `group-003604-041b343ab1bb`
Grouped report: `Docs/researches/groups/group-003604-041b343ab1bb_research.md`

## `sources/bpf-next/fs/lockd/trace.h`
- Purpose: tracepoint definitions for lockd client-visible lock operations.
- Important symbols/config: `TRACE_SYSTEM lockd`; `NLM_STATUS_LIST` conditionally includes extra v4 statuses under `CONFIG_LOCKD_V4`; `DECLARE_EVENT_CLASS(nlmclnt_lock_event)` captures owner-handle CRC, `svid`, file-handle hash, range, socket address, and NLM status; concrete events are `nlmclnt_test`, `nlmclnt_lock`, `nlmclnt_unlock`, and `nlmclnt_grant`.
- Dependencies/integration: uses tracing infrastructure, `crc32_le` to anonymize owner handles, and `nfs_fhandle_hash()` for compact file-handle display. Included by code that emits tracepoints and by `trace.c` for definition.
- Risks: event payload intentionally hashes rather than dumps raw owner/file handle content, so debugging exact wire state may still require other instrumentation; status enumeration depends on the protocol config and must stay in sync with NLM constants.
- Study notes: `show_nlm_status()` maps on-wire `__be32` status after `be32_to_cpu` in `TP_fast_assign`, so trace output is human-readable without manual decoding.
