# Research: sources/bcc/tools/llcstat.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/llcstat.py`
- Purpose: samples hardware cache reference and miss perf events and summarizes them by PID or PID/TID plus CPU.
- Important symbols/config: BPF `key_t` includes `cpu`, `pid`, `tid`, and `comm`; `GET_TID` compile-time toggle decides whether `tid` is the real TID or duplicated PID; userspace computes hit rate from `ref_count` and `miss_count`.
- Dependencies/integration: attaches two perf-event programs with `PerfType.HARDWARE` and `PerfHWConfig.CACHE_MISSES/CACHE_REFERENCES`.
- Risks/study notes: results are sample-period scaled counts rather than exact hardware totals; hit rate clamps negative values caused by sampling skew; tool warns that VMs may not expose these perf events.
