# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/unsupported_ops.c

Source group: `group-004598-3db81ea40a04`
Grouped report: `Docs/researches/groups/group-004598-3db81ea40a04_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/unsupported_ops.c`
Purpose: negative struct-ops attach test. Important symbols: program `unsupported_ops` marked `__failure` and `.struct_ops.link` instance `testmod` assigning `.unsupported_ops`. Dependencies/integration: depends on test kmod ABI in `bpf_testmod.h`. Risks/study: loader/verifier should reject attach to a struct-ops member not supported by the target ops type.
