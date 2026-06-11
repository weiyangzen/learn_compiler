# Research: sources/bpf-next/tools/testing/selftests/mm/mlock2.h

Source group: `group-004635-be85ef8dd4af`
Grouped report: `Docs/researches/groups/group-004635-be85ef8dd4af_research.md`

## `sources/bpf-next/tools/testing/selftests/mm/mlock2.h`
- Purpose/integration: shared helper header for the mlock selftests, providing a direct `mlock2_()` wrapper and a `seek_to_smaps_entry()` locator.
- Key points: integration is purely by inclusion from the two mlock test files; risks/study notes: `mlock2_()` is suspicious because `syscall()` already returns `-1` and sets `errno`, but this wrapper overwrites `errno` with `ret`, which would be `-1` on failure, and `seek_to_smaps_entry()` depends on permissive parsing of `/proc/self/smaps` lines.
