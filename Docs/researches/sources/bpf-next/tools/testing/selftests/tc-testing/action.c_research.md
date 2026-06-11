# Research: sources/bpf-next/tools/testing/selftests/tc-testing/action.c

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/action.c`
Purpose: minimal eBPF action object used as a fixture by tc action tests. Important symbols/config: sectioned entry points `action_ok` returning `TC_ACT_OK` and `action_ko` that writes `s->data = 0x0` before returning OK, plus GPL license section. Dependencies/integration: compiled into `action-ebpf` and referenced by JSON cases that load BPF action sections by name. Risks/study notes: `action_ko` is intentionally invalid/unsafe from verifier perspective, making it a negative test asset.
