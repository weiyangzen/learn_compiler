# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/user_ringbuf_success.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/user_ringbuf_success.c`
Purpose: positive end-to-end user ring buffer protocol tests plus basic drain/read coverage. Important symbols: `user_ringbuf`, `kernel_ringbuf`, process filter globals, `record_sample()`, protocol handlers `read_protocol_msg()` and `publish_next_kern_msg()`, and counters `read`, `kern_mutated`, `user_mutated`, `expected_user_mutated`. Dependencies/integration: attached to syscall fentry hooks; uses `bpf_user_ringbuf_drain()`, `bpf_dynptr_read()/data()`, `bpf_loop()`, and kernel ringbuf reserve/submit helpers. Risks/study: the protocol test checks both directions: user messages mutate kernel-side state, then kernel publishes the next expected messages.
