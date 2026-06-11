# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/iters_testmod_seq.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/iters_testmod_seq.c`
Purpose: tests a custom ksym-backed iterator type `bpf_iter_testmod_seq`. Important symbols are the opaque iterator struct, `*_new/next/value/destroy` ksyms, `bpf_for_each(testmod_seq, ...)`, and expected-state log checks for active/drained iterator states. Risks: calling the getter before initialization or after destroy is invalid; this file also shows that “getter on live iterator” is part of the supported ABI.
