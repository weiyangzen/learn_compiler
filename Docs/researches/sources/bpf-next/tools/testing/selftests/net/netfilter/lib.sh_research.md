# Research: sources/bpf-next/tools/testing/selftests/net/netfilter/lib.sh

Source group: `group-004649-a45fc45296de`
Grouped report: `Docs/researches/groups/group-004649-a45fc45296de_research.md`

## `sources/bpf-next/tools/testing/selftests/net/netfilter/lib.sh`
Purpose: thin wrapper around the parent net selftest `lib.sh`, adding a local `checktool()` helper that turns missing prerequisites into kselftest skips. Integration role: shared utility imported by nearly all netfilter shell tests. Study note: centralizes skip semantics but otherwise delegates to the broader selftests library.
