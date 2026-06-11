# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-find-errors.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-find-errors.sh`
- Purpose: opens build/runtime diagnostic files in an editor for manual inspection.
- Important symbols: scans `Make.out` for errors/warnings and `console.log.diags` counterparts, defaulting to `$EDITOR` or `vi`.
- Dependencies/integration: often driven indirectly by `kvm-recheck.sh` with `EDITOR=echo` to count errors without interactive editing.
- Risks/study notes: behavior changes materially with `EDITOR`; file discovery conventions (`*.diags`) are part of the contract.
