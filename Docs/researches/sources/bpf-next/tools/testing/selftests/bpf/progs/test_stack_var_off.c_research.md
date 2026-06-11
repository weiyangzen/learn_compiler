# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_stack_var_off.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_stack_var_off.c`
- Purpose/integration: tracepoint program validating verifier handling of variable-offset stack writes and reads.
- Key symbols/deps/risks: globals `input`, `test_pid`, `probe_res`; `probe()` copies 4 bytes to a local stack buffer, computes `len`/`last`, performs `stack_buf[len] = 42`, then reads `stack_buf[last]`. The comment explains the exact verifier nuance: the variable-offset write suppresses an otherwise-failing uninitialized-stack read check.
