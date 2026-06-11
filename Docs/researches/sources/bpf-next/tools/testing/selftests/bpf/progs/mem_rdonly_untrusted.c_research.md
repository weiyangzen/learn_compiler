# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/mem_rdonly_untrusted.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/mem_rdonly_untrusted.c`
Purpose: tests the `rdonly_untrusted_mem` pointer class from BTF-id-derived memory and `bpf_rdonly_cast()`. Positive cases do loads of varying size/alignment, ignore offset tracking in a long loop, mix different rdonly sources, and prove null checks work; negative cases reject writes, atomics, passing rdonly memory to trusted kfuncs or helpers, and helper-arg type mismatches. Study note: this file is the clearest source for the intended semantics of `rdonly_untrusted_mem`.
