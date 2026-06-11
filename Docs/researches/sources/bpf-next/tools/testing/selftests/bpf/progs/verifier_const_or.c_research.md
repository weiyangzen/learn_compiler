# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_const_or.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_const_or.c`
- Purpose: ensures `|=` on constants preserves constant-ness for verifier reasoning, but does not bypass stack bounds.
- Important symbols/config: four tracepoint programs cover immediate-immediate and reg-immediate OR, each in safe and unsafe sizes for `bpf_probe_read_kernel`.
- Dependencies/integration: hinges on `bpf_probe_read_kernel` size argument checking.
- Risks/study notes: this is a precision regression test for constant folding in the abstract domain. The negative cases prove constant preservation must still feed normal stack bound checks.
