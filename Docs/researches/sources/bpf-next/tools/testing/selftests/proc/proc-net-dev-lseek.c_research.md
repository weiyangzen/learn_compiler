# Research: sources/bpf-next/tools/testing/selftests/proc/proc-net-dev-lseek.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/proc-net-dev-lseek.c`
- Purpose: tests that `lseek(fd, 0, SEEK_SET)` works on `/proc/net/dev` and truly rewinds the file.
- Important symbols: creates fresh net namespace via `unshare(CLONE_NEWNET)` for deterministic contents; reads file twice with rewind and compares byte-for-byte.
- Dependencies/integration: depends on network namespaces and `/proc/net/dev` seek semantics. Returns `4` on namespace unavailability.
- Risks/study notes: explicitly avoids validating file contents beyond non-emptiness; ABI target is seek behavior only.
