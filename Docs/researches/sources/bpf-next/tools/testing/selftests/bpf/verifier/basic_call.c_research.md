# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/basic_call.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/basic_call.c`
- Purpose: basic validation of helper-call instruction encoding and argument initialization.
- Important symbols/config: raw `BPF_CALL` opcode misuse cases, invalid helper ID case, and two `get_cgroup_classid` cases showing bad vs preserved `R1` context register usage.
- Dependencies/integration: uses `.prog_type = BPF_PROG_TYPE_SCHED_CLS` for helper availability context.
- Risks/study notes: good starter file for raw instruction encoding constraints: source mode, reserved fields, and helper existence are all checked separately.
