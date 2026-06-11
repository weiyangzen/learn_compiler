# Research: sources/bcc/libbpf-tools/runqlat.c

Source group: `group-000069-ea1c25ec6120`
Grouped report: `Docs/researches/groups/group-000069-ea1c25ec6120_research.md`

## `sources/bcc/libbpf-tools/runqlat.c`
Purpose: CLI/front-end for `runqlat`; parses options, configures the BPF program, attaches tracepoints, and prints/deletes histograms on an interval.

Important symbols/configuration:
- `struct env` controls interval/count, PID filter, units, grouping mode, timestamping, verbosity, and cgroup mode.
- `parse_arg()` enforces mutual exclusion only later in `main()` for `-P`, `-L`, `--pidnss`.
- `print_log2_hists()` iterates `hists`, prints per-key headers when requested, then deletes all map entries to reset the interval.
- `probe_tp_btf("sched_wakeup")` selects BTF tracepoints vs raw tracepoints.
- `obj->rodata->...` wires all runtime filters into the BPF object before load.

Dependencies:
- `runqlat.skel.h` generated skeleton.
- `trace_helpers.h` for `probe_tp_btf()`, `print_log2_hist()`, `str_timestamp()`.
- libbpf APIs for open/load/attach and map access.

Integration role:
- Owns feature negotiation with the kernel and cgroup map population.
- Converts the BPF-side histogram map into human-readable output.

Risks:
- Histogram cleanup happens by deleting map keys after printing; concurrent updates during iteration can race with interval boundaries.
- Error messages contain minor typos (`"invalid internal"`, `"cann't"`), which can hinder polish but not behavior.
- `open()` failure for cgroup path prints without newline and exits through common cleanup.
- Default `interval`/`times` are very large sentinel values rather than “run forever” flags.

Study notes:
- The BPF program uses map-based histograms rather than mmap’d BSS, unlike `runqlen`.
- The cgroup path is passed as an FD in `cgroup_map[0]`, a common libbpf-tools pattern.
