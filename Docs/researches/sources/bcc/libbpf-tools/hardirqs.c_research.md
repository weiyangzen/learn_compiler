# Research: sources/bcc/libbpf-tools/hardirqs.c

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/hardirqs.c`
User-space controller for hard IRQ accounting. It parses output mode switches (`-d`, `-N`, `-C`, `--cpu`, timestamps, cgroup path), disables either BTF tracepoint or raw tracepoint variants based on `probe_tp_btf("irq_handler_entry")`, fills rodata filters, and optionally populates `cgroup_map` with an opened cgroup FD. `print_map()` prints either totals/max per IRQ or log2 histograms, then deletes map entries so each interval is fresh. Main dependencies are the generated skeleton and `trace_helpers.h` for timestamps and histogram printing. Risks/study notes: CPU filter parsing uses `atoi()` after setting `errno = 0`, so malformed non-numeric strings are not robustly rejected; cgroup FD lifetime is managed in user space and closed on exit.
