# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_user_ringbuf.h

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_user_ringbuf.h`
- Purpose/integration: shared test ABI header for user ring buffer messaging.
- Key symbols/deps/risks: operation sizes `TEST_OP_64/32`, enum `test_msg_op`, request struct `test_msg`, and result struct `sample`. The enum ordering matters because comments say `TEST_MSG_OP_NUM_OPS` must remain last.
