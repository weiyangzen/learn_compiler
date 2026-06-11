# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_rename.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_rename.c`
- Purpose: measures userspace trigger overhead for writing `/proc/self/comm`, optionally with different BPF attachment mechanisms on the underlying kernel path.
- Important symbols: `ctx.skel`, `ctx.hits`, `ctx.fd`, `setup_ctx()`, `attach_bpf()`, six setup variants (`base`, `kprobe`, `kretprobe`, `rawtp`, `fentry`, `fexit`), and corresponding `bench_rename_*` descriptors.
- Dependencies/integration: uses `test_overhead.skel.h` and generic `hits_drops_report_*` helpers from the bench framework.
- Risks/study notes: only supports one producer and no consumers. It counts successful userspace writes, not BPF-side event counts, so it is primarily an overhead comparison harness.
