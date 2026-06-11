# Research: sources/bpf-next/drivers/net/wireguard/selftest/ratelimiter.c

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/selftest/ratelimiter.c`
Purpose: `DEBUG`-only selftests for ratelimiter timing, refcounted init/uninit, and max-capacity behavior. Important symbols: `expected_results`, `timings_test`, `capacity_test`, `wg_ratelimiter_selftest`.
Dependencies/integration: reaches into `ratelimiter.c` internals because it is included from that C file. Risks/study notes: timing tests deliberately skip under KASAN/UBSAN and retry on scheduler jitter; this is implementation-coupled, not a stable external test harness.
