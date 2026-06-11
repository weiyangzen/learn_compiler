# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_iterating_callbacks.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_iterating_callbacks.c`
Verifier regression suite for iterator-style helpers and the `may_goto`/loop machinery. Key symbols are `map`, `ringbuf`, `choice_arr`, callback state structs, and many small programs annotated with `__success`, `__failure`, `__msg`, `__retval`, or `__flag(BPF_F_TEST_STATE_FREQ)` to pin expected verifier outcomes across `bpf_loop()`, `bpf_for_each_map_elem()`, `bpf_user_ringbuf_drain()`, `bpf_find_vma()`, open-coded iterator helpers, and raw inline-assembly `may_goto` forms. Integration role is a high-density selftest for loop widening, iteration limits, nested callback state exploration, conditional loop breaking, and JIT/verifier handling of special jump opcodes; the main risk area is subtle state-pruning or precision bugs making invalid callback-carried state look safe.
