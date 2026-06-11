# Research: sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-log.h

Source group: `group-002013-31c39138ddd3`
Grouped report: `Docs/researches/groups/group-002013-31c39138ddd3_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/rtrs/rtrs-log.h`
- Purpose: thin logging wrapper that prefixes messages with session name.
- Important symbols:
  `rtrs_err`, `rtrs_err_rl`, `rtrs_wrn`, `rtrs_wrn_rl`, `rtrs_info`, `rtrs_info_rl`, all built on `rtrs_log`.
- Dependencies:
  expects `obj->sessname` and kernel printk helpers.
- Integration role:
  standardizes client/server/core logging without repeating session formatting.
- Risks:
  macros assume the passed object has a `sessname` member; misuse is a compile-time/semantic hazard.
- Study notes:
  rate-limited variants are used heavily in fast/error paths to contain noisy RDMA failures.
