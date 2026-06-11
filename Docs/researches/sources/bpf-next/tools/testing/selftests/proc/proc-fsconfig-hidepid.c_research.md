# Research: sources/bpf-next/tools/testing/selftests/proc/proc-fsconfig-hidepid.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/proc-fsconfig-hidepid.c`
- Purpose: verifies procfs `hidepid` mount parameter accepts string forms through the fsopen/fsconfig API and rejects binary configuration.
- Important symbols: local wrappers `fsopen()` and `fsconfig()` call raw syscalls; `FSCONFIG_SET_BINARY` with key `"hidepid"` must fail `EINVAL`; string `"2"` and `"invisible"` must succeed.
- Dependencies/integration: depends on mount API syscalls from `linux/mount.h` / `linux/unistd.h`, and on procfs parameter parsing.
- Risks/study notes: very narrow API contract test; it asserts rather than reporting nuanced failures, and assumes `"invisible"` is a valid alias.
