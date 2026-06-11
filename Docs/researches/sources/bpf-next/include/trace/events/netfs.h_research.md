# Research: sources/bpf-next/include/trace/events/netfs.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/netfs.h`
- Purpose: extensive trace framework for network filesystem read/write requests, subrequests, failures, refcounting, folio state, collection logic, and folio queues.
- Important symbols: many enum tables (`netfs_read_traces`, `netfs_rreq_traces`, `netfs_sreq_sources`, etc.) exported to userspace, plus events like `netfs_read`, `netfs_rreq`, `netfs_sreq`, `netfs_failure`, `netfs_folio`, `netfs_write`, `netfs_collect*`, and `netfs_folioq`.
- Dependencies/integration: tightly coupled to netfs/fscache internal types (`netfs_io_request`, `netfs_io_subrequest`, `netfs_inode`, `folio_queue`) and their debug ids/flags.
- Risk/study note: this is one of the richer state-machine trace headers in the set; understanding it requires following the request/subrequest lifecycle and the symbolic enums defined here.
