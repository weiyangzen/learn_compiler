# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_load_acquire.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_load_acquire.c`
Tests `BPF_LOAD_ACQ` atomic load instructions for valid sizes, pointer classes, alignment, and register validity, gated by `CAN_USE_LOAD_ACQ_STORE_REL`. Important symbols are the raw instruction encodings via `BPF_ATOMIC_OP`, the positive 8/16/32/64-bit stack tests, and the negative cases for scalar, ctx, packet, flow-key, sock, and invalid-register sources. Integration role is verifier front-end coverage for new atomic memory-ordering opcodes; risk is mismatch between verifier acceptance and JIT/backend support.
