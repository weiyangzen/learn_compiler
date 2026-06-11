# Research: sources/bpf-next/tools/testing/selftests/proc/proc-subset-pid.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/proc-subset-pid.c`
- Purpose: tests `mount -t proc -o subset=pid` hiding all non-pid top-level proc entries except `self` and `thread-self`.
- Important symbols: `make_private_proc()` unshares mount namespace and remounts `/proc`; `string_is_pid()` validates numeric names; main iterates `readdir()` and separately confirms `/proc/cpuinfo` readlink/open fail `ENOENT`.
- Dependencies/integration: mount namespace support plus procfs `subset=pid` mount option.
- Risks/study notes: validates directory entry types too, so it is stricter than pure visibility checks.
