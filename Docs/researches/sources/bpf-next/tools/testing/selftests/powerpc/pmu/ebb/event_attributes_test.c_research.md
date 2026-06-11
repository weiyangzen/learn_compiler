# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/event_attributes_test.c

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/event_attributes_test.c`
Negative/positive API test for perf EBB event attributes: it verifies required PMC selection, exclusivity, no `freq`, no `sample_period`, no `enable_on_exec`, no `inherit`, group-consistency of the EBB bit, and task-only usage. It is valuable as an encoded spec for what the kernel perf EBB interface is supposed to reject.
