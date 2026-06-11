# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_uprobes.sh

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/run_bench_uprobes.sh`
- Purpose: batch runner for syscall/usermode count plus uprobe/uretprobe/USDT variants.
- Important symbols: brace-expanded test list `{uprobe,uretprobe}-{nop,push,ret,nop5}`, `usdt-nop`, `usdt-nop5`, and the same tail/cut parsing pattern as other wrappers.
- Dependencies/integration: assumes the corresponding `trig-*` benches are built and available.
- Risks/study notes: `nop5` and USDT variants are only present on x86_64 in the benchmark source, so portability is limited.
