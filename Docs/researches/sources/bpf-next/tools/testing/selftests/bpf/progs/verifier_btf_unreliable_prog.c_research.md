# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_btf_unreliable_prog.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_btf_unreliable_prog.c`
- Purpose: defines a kprobe program with intentionally wrong context typing to mark it unsuitable for freplace/BTF-based trust.
- Important symbols/config: `struct whatever {}` and `btf_unreliable_kprobe(struct whatever *ctx)`; comment explicitly says context type is wrong.
- Dependencies/integration: includes `vmlinux.h`, tracing helpers, and CO-RE headers, but the program body is trivial.
- Risks/study notes: the significance is metadata, not instructions. Useful as a negative fixture when studying how selftests distinguish “loadable” from “BTF-reliable/replacable.”
