# Research: sources/bpf-next/drivers/interconnect/internal.h

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/internal.h`
- Purpose: private core header for internal request/path structures and a couple of non-UAPI helpers.
- Important symbols/configuration: `struct icc_req` stores node linkage, owning device, enable flag, optional tag, and avg/peak votes; `struct icc_path` is a flex-array of `icc_req`s with a name and hop count.
- Dependencies/integration: included by `core.c`, tests, and the debugfs client; also exposes internal-only declarations for `icc_get()` and `icc_debugfs_client_init()`.
- Risks/study notes: request enable state is part of aggregation semantics, so disabled paths remain attached to node request lists but contribute zero bandwidth.
