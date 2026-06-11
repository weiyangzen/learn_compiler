# Research: sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/bpf.json

Source group: `group-004668-278fd968f7ef`
Grouped report: `Docs/researches/groups/group-004668-278fd968f7ef_research.md`

## `sources/bpf-next/tools/testing/selftests/tc-testing/tc-tests/actions/bpf.json`
Purpose: declarative tc action tests covering classic BPF and eBPF action add/replace/delete/list/flush behaviors. Important symbols/config: loads cBPF bytecode strings or `action-ebpf` object sections (`action-ok`/`action-ko`), validates exit codes, index bounds, duplicate indexes, cookies, and invalid goto-chain replacement. Dependencies/integration: depends on `$TC`, `$EBPFDIR/action-ebpf`, regex matching of tc output, and action flush/setup teardown semantics. Risks/study notes: mixes positive and negative verifier/front-end cases; good source for how tc action objects surface index/ref/control metadata.
