# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer_mim.c

Source group: `group-004589-eaeae8768df5`
Grouped report: `Docs/researches/groups/group-004589-eaeae8768df5_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/timer_mim.c`
- Purpose: tests timers inside map-in-map setups and verifies both allowed and rejected configurations.
- Important symbols: `timer_mim()`, `serial_test_timer_mim()`. It checks a running counter in `.bss->cnt`, validates `err`/`ok`, then deletes an inner map from `outer_arr` and ensures callbacks stop.
- Dependencies: `timer_mim.skel.h`, `timer_mim_reject.skel.h`, libbpf print suppression for the reject case.
- Integration role: covers both verifier rejection and runtime lifetime semantics when inner maps containing timers are removed.
- Risks: timing-based polling (`usleep(200)` loops) assumes callbacks fire promptly enough to show progress and later quiescence.
- Study notes: the explicit `close(bpf_map__fd(timer_skel->maps.inner_htab))` before deleting from `outer_arr` is part of the lifetime test, not incidental cleanup.
