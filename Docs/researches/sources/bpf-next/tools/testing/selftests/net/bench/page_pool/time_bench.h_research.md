# Research: sources/bpf-next/tools/testing/selftests/net/bench/page_pool/time_bench.h

Source group: `group-004639-514618ee4fb8`
Grouped report: `Docs/researches/groups/group-004639-514618ee4fb8_research.md`

## `sources/bpf-next/tools/testing/selftests/net/bench/page_pool/time_bench.h`
Header defining the benchmark ABI: `time_bench_record`, synchronization structs, TSC helpers, PMU helpers, and inline `time_bench_start/stop`. It is binary-tooling-relevant because record layout and flags (`TIME_BENCH_LOOP/TSC/WALLCLOCK/PMU`) are shared between benchmark bodies and reporting code. Study notes: TSC assembly is x86-specific and comments explicitly warn about guests/other architectures; this is reusable but not architecture-neutral.
