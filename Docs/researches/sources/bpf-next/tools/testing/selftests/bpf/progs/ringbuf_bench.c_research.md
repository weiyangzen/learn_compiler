# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/ringbuf_bench.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/ringbuf_bench.c`
Purpose: ring buffer producer benchmark supporting reserve/submit and output modes. Key symbols are `ringbuf`, tuning globals `batch_cnt/use_output/bench_producer/wakeup_data_size`, counters `dropped`/`hits`, and `get_flags()` which chooses wakeup behavior using `bpf_ringbuf_query()`. Integration role is throughput and wakeup-policy benchmarking rather than semantic validation.
