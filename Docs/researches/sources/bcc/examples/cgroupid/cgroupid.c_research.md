# Research: sources/bcc/examples/cgroupid/cgroupid.c

Source group: `group-000062-f4582e97f925`
Grouped report: `Docs/researches/groups/group-000062-f4582e97f925_research.md`

## `sources/bcc/examples/cgroupid/cgroupid.c`
- Purpose: small utility that resolves a cgroup v2 directory to its kernel cgroup ID.
- Important symbols/deps: custom `struct cgid_file_handle` matches expected `name_to_handle_at` output; `get_cgroupid()` verifies `CGROUP2_SUPER_MAGIC`, reads an 8-byte file handle, and returns the embedded `uint64_t`; CLI supports `number` and `hex`.
- Integration/risk/study: tightly coupled to Linux kernel/file-handle ABI details and cgroup v2 only; hard exits on errors and assumes handle size `8`, which is the key portability assumption.
