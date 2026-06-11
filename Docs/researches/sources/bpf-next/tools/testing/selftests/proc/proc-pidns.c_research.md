# Research: sources/bpf-next/tools/testing/selftests/proc/proc-pidns.c

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/proc-pidns.c`
- Purpose: kselftest harness covering procfs `pidns=` mount targeting via string path, fsconfig string, fsconfig fd, and reconfiguration failure cases.
- Important symbols: fixture `ns` captures host mount/pid namespaces and builds a detached “dummy” pid namespace bind-mounted at `/tmp/dummy/pidns`; tests validate visibility using `access()`/`faccessat()` and expected `-ENOENT`/`-EBUSY`.
- Dependencies/integration: uses `unshare`, `setns`, `fsopen/fsconfig/fsmount`, bind mounts, tmpfs-backed `/tmp`, and `kselftest_harness.h`.
- Risks/study notes: relies on many transitive libc/kernel declarations through included headers; tests behavior by file reachability rather than inspecting mount metadata directly.
