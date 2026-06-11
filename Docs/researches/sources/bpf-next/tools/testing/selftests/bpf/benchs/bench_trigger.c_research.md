# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_trigger.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_trigger.c`
- Purpose: large trigger-overhead suite covering syscall counting, in-kernel batched driver execution, many kernel attachment types, many uprobe/uretprobe variants, and optional USDT cases.
- Important symbols: `args.batch_iters`, `ctx.driver_prog_fd`, `base_hits[MAX_BUCKETS]`, `inc_counter()`, `trigger_producer()` vs `trigger_producer_batch()`, `setup_ctx()/load_ctx()`, the various `trigger_*_setup()` and `usetup()` helpers, and the macro-generated `bench_trig_*` definitions.
- Dependencies/integration: uses `trigger_bench.skel.h`, `trace_helpers.h` / `bpf_util.h`, libbpf multi-kprobe/uprobe/USDT attach APIs, `bpf_prog_test_run_opts()` for mostly in-kernel looping, and `get_uprobe_offset()`/`bpf_get_ksyms()` from visible helper headers.
- Risks/study notes: there is a deliberate split between usermode counters and BPF-side counters to avoid measurement distortion. Multi-all modes depend on kallsyms filtering and are explicitly unsafe on some debug kernels. Several uprobe targets are arch-specific (`__x86_64__` gates nop5 and USDT cases).
