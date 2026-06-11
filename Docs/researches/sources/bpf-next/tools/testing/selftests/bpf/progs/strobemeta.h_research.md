# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/strobemeta.h

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/strobemeta.h`
Core implementation for a large raw-tracepoint BPF program that harvests per-thread TLS-backed metadata, stacks, and payload into perf events. Important symbols are the `strobe_*` data structures, maps (`samples`, `stacks_*`, `sample_heap`, `strobemeta_cfgs`), TLS-mode machinery in `calc_location()`, payload readers (`read_int_var`, `read_str_var`, `read_map_var`), and `read_strobe_meta()/on_event()`; major risks are verifier complexity, bounded-payload arithmetic, arch/TLS ABI assumptions, and the deliberately partial `task_struct` model (`tls_base = (void *)task` placeholder).
