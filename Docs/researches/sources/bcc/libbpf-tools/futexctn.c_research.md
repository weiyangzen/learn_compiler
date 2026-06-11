# Research: sources/bcc/libbpf-tools/futexctn.c

Source group: `group-000066-476ef6862744`
Grouped report: `Docs/researches/groups/group-000066-476ef6862744_research.md`

## `sources/bcc/libbpf-tools/futexctn.c`
User-space frontend for the futex contention tracer. It parses filters (`pid`, `tid`, `lock`), output mode (`summary`, `milliseconds`, `timestamp`), and stack-map sizing knobs, then writes those values into skeleton rodata and map definitions before load via `bpf_map__set_value_size()` and `bpf_map__set_max_entries()`. Output is driven by `print_map()`, which iterates `hists`, prints contention summary and optional user stack trace, then deletes each key to make the next interval incremental. Symbolization depends either on `blazesym` or the older `syms_cache` path selected by `USE_BLAZESYM`. Risks/study notes: average latency divides by `hist.contended`, so correctness depends on BPF always incrementing that counter with every populated histogram; stack lookup failures are tolerated and rendered as missed/unknown; cleanup is interval-based rather than program-lifetime based.
