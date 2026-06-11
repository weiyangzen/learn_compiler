# Research: sources/bpf-next/tools/perf/bench/uprobe.c

Source group: `group-004440-6b4e8d55960f`
Grouped report: `Docs/researches/groups/group-004440-6b4e8d55960f_research.md`

## `sources/bpf-next/tools/perf/bench/uprobe.c`
- Purpose: benchmarks overhead of baseline `usleep(1000)` calls versus several BPF uprobe/uretprobe attachment modes.
- Important symbols: `enum bench_uprobe`; `bench_uprobe__setup_bpf_skel()` loads `bench_uprobe.skel.h`, sets `uprobe_opts.func_name = "usleep"`, and conditionally attaches one program; `bench_uprobe_format__default_fprintf()` tracks baseline and previous results across invocations; `bench_uprobe()` performs timing.
- Dependencies: optional `HAVE_BPF_SKEL`, libbpf BPF skeleton/link API, perf bench formatting, time constants from kernel headers.
- Integration role: `perf bench uprobe <variant>` under the uprobe benchmark collection; specifically tests system-wide uprobes on `libc.so.6:usleep`.
- Risks: `binary_path` is hardcoded to `"libc.so.6"`, so resolution depends on loader/libbpf behavior; if BPF skeleton support is absent, setup becomes a no-op and non-baseline variants silently run as baseline-like timing; baseline/previous deltas are static state shared across calls within one process.
- Study notes: useful for understanding how perf’s bench code conditionally compiles around BPF skeleton availability without changing the CLI surface.
