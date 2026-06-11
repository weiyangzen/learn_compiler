# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/sleepable.c

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/sleepable.c`
Purpose: verifies which program/attach-type combinations accept `BPF_F_SLEEPABLE`, and explicitly rejects a raw tracepoint on a non-faultable tracepoint. Important configuration is the matrix of `.prog_type`, `.expected_attach_type`, `.kfunc`, `.flags = BPF_F_SLEEPABLE`, and `.runs = -1`. Integration role: policy coverage for sleepable-program attach constraints. Risks/study notes: the second “sleepable fexit accept” entry still declares `BPF_TRACE_FENTRY` in the visible snippet, so treat the visible fields literally rather than assuming intent.
