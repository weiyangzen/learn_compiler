# Research: sources/bpftrace/src/util/bpf_names.cpp

Source group: `group-004698-56a876a28d2b`
Grouped report: `Docs/researches/groups/group-004698-56a876a28d2b_research.md`

## `sources/bpftrace/src/util/bpf_names.cpp`
Implements BPF program-name sanitization for verifier/kernel symbol constraints: invalid identifier characters become `_`, and names over legacy `KSYM_NAME_LEN` are truncated with a hash suffix. It depends only on standard algorithms/formatting. Integration role: generates safe BPF function/section names for emitted object code. Risk: hash-based truncation preserves uniqueness probabilistically, not absolutely.
