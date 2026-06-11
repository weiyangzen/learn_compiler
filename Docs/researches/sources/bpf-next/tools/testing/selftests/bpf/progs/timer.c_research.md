# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/timer.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/timer.c`
Purpose: comprehensive BPF timer selftest covering array/hash/LRU maps, absolute timers, CPU-pinned timers, cancellation semantics, callback rearming, eviction, async cancel, and NMI race cases. Important symbols: multiple timer-bearing maps (`hmap`, `hmap_malloc`, `array`, `lru`, `abs_timer`, `race_array`), callbacks `timer_cb1/2/3`, `timer_cb_pinned`, race helpers, and status globals `err`, `ok`, `*_hits`, `*_check`. Dependencies/integration: uses `fentry`, `syscall`, and `perf_event` programs to seed timers and observe async contexts; exercises `bpf_timer_init/start/cancel/cancel_async/set_callback` and map lifetime interactions. Risks/study: many assertions are encoded as bit flags in `err/ok`; several checks intentionally probe edge cases like self-cancel deadlock avoidance, LRU reuse, map deletion during callbacks, and NMI-safe async cancellation.
