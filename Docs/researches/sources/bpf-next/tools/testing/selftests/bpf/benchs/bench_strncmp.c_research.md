# Research: sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_strncmp.c

Source group: `group-004576-7c889fa434ba`
Grouped report: `Docs/researches/groups/group-004576-7c889fa434ba_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/benchs/bench_strncmp.c`
- Purpose: compares two BPF string-compare implementations, one using a helper and one not, with configurable comparison length.
- Important symbols: `args.cmp_str_len`, `strncmp_parse_arg()`, `strncmp_setup()`, `strncmp_attach_prog()`, `strncmp_no_helper_setup()`, `strncmp_helper_setup()`, and exported `bench_strncmp_no_helper` / `bench_strncmp_helper`.
- Dependencies/integration: uses `strncmp_bench.skel.h`, fills both rodata (`target`, `cmp_str_len`) and bss (`str`) before load, and triggers the BPF side via `getpgid`.
- Risks/study notes: benchmark input is randomized at setup time, but then intentionally tweaked so `bss->str < rodata->target` near the end of the compared range. It supports no consumers and measures only BPF-side `hits`.
