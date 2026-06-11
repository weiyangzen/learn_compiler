# Research: sources/bpf-next/kernel/trace/ring_buffer_benchmark.c

Source group: `group-003944-749dc40fd0b8`
Grouped report: `Docs/researches/groups/group-003944-749dc40fd0b8_research.md`

## `sources/bpf-next/kernel/trace/ring_buffer_benchmark.c`
- Purpose: loadable benchmark/test module that stress-writes to a trace ring buffer and optionally runs a concurrent consumer, reporting throughput and corruption signals via `trace_printk()`.
- Important configuration: module params `disable_reader`, `write_iteration`, producer/consumer nice levels, and FIFO scheduling modes. Runtime constants: `RUN_TIME=10s`, `SLEEP_TIME=10s`, `wakeup_interval`.
- Producer path: `ring_buffer_producer()` repeatedly reserves 10-byte events, writes the current CPU ID, counts `hit` vs `missed`, periodically wakes the consumer, and summarizes entries, overruns, and throughput in events/ns.
- Consumer path: alternates between event-by-event reads (`read_event()`) and page reads (`read_page()`), validating that payload CPU IDs match expectations and checking page-level event parsing logic.
- Threading: `ring_buffer_producer_thread()` resets the buffer each cycle, coordinates startup with `read_start`, runs the benchmark, then sleeps. `ring_buffer_consumer_thread()` loops calling `ring_buffer_consumer()` until stop/error. Completions `read_start` and `read_done` coordinate shutdown.
- Dependencies: ring buffer public API, kernel threads, scheduling policy helpers (`sched_set_fifo`, `sched_set_fifo_low`, `set_user_nice`), `ktime`.
- Risks/study notes: `TEST_ERROR()` turns any corruption into a single WARN and sticky failure; `read_page()` manually decodes raw page contents and is useful as a reference for on-page event layout; benchmark results are sensitive to scheduler policy and whether the reader is enabled.
