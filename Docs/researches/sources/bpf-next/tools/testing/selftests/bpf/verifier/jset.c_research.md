# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/jset.c

Source group: `group-004606-337fe5ce5f47`
Grouped report: `Docs/researches/groups/group-004606-337fe5ce5f47_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/jset.c`
Purpose: focused tests for 64-bit `BPF_JSET` behavior, including functional bitmask checks, sign-extension of 32-bit immediates, constant-folding, and verifier range narrowing after bit tests. Key pieces are `BPF_JMP_IMM/REG(BPF_JSET, ...)`, randomized helper output, and paired accept/reject expectations for privileged and unprivileged modes. Integration role: complements `jmp32.c` by covering full-width `JSET` and verifier reasoning around known/unknown bits. Risks/study notes: the same opcode is used both as a runtime branch and as a verifier fact source; “known const compare” cases are mostly about verifier reachability, not packet logic.
