# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_cgroup_inv_retcode.c

Source group: `group-004599-31e46c38ca6f`
Grouped report: `Docs/researches/groups/group-004599-31e46c38ca6f_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_cgroup_inv_retcode.c`
- Purpose: verifies return-code range enforcement for `cgroup/sock` programs.
- Important symbols/config: seven tiny programs vary `r0` from known-good `{0,1}` to wider scalar ranges, constant `2`, context pointer, and unknown scalar multiplication.
- Dependencies/integration: tied to cgroup socket hook semantics where only `[0,1]` is valid.
- Risks/study notes: file is mostly about exit-state scalar refinement. Negative cases show three distinct verifier complaints: precise out-of-range constants, context type in `R0`, and unknown scalar not provably within the accepted domain.
