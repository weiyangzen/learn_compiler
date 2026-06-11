# Research: sources/bpf-next/tools/testing/selftests/bpf/verifier/event_output.c

Source group: `group-004605-04f10a85e816`
Grouped report: `Docs/researches/groups/group-004605-04f10a85e816_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/verifier/event_output.c`
- Purpose: reusable instruction template testing `bpf_perf_event_output()` availability across program types.
- Important symbols/config: macro `__PERF_EVENT_INSNS__` builds a stack struct payload and helper call; repeated cases vary only `.prog_type` and sometimes `.expected_attach_type`.
- Dependencies/integration: harness supplies `.fixup_map_event_output` for the perf-event array map FD.
- Risks/study notes: this is more about helper allowlists and calling convention than payload logic.
