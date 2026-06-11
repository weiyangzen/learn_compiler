# Research: sources/bpf-next/tools/testing/selftests/net/tcp_ao/bench-lookups.c

Source group: `group-004654-f2c93d2a1cc6`
Grouped report: `Docs/researches/groups/group-004654-f2c93d2a1cc6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/tcp_ao/bench-lookups.c`
- Purpose: benchmark TCP-AO key lookup costs for add/delete/connect paths as key counts scale.
- Important symbols/config: `nr_keys[] = {512,1024,2048,4096,8192}`, `BENCH_NR_ITERS=100`, `bench_stats` with Welford accumulation, and global `test_ips` shared between threads.
- Core implementation: server side installs many AO keys and routes, then benchmarks key deletion/re-addition and accepts connections; client side binds to many source IPs, installs one AO key per socket, and measures connect latency. `measure_call()` centralizes nanosecond timing.
- Dependencies/integration: built against `aolib.h` and its helpers for namespace setup, socket creation, route programming, AO setsockopt wrappers, synchronization, and counter assertions.
- Risks/study notes: `test_print_stats()` appears to compute stddev from `bs->mean` instead of `bs->s2`, so reported deviation is likely wrong; `client_fn()` prints “random-search” after calling `bench_connect_client(..., false)`, which looks like a copy/paste bug in the benchmark mode selection.
