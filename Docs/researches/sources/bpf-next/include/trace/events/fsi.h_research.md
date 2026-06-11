# Research: sources/bpf-next/include/trace/events/fsi.h

Source group: `group-003856-631ec989a133`
Grouped report: `Docs/researches/groups/group-003856-631ec989a133_research.md`

## `sources/bpf-next/include/trace/events/fsi.h`
- Purpose: generic FSI bus tracepoints for master reads/writes/results, break/scan/unregister, slave discovery, and device enumeration.
- Important symbols/config: events record `master->idx`, link/id/address/size tuples, copied data payloads up to 4 bytes, scan state, CFAM IDs, device engine type/unit/version.
- Dependencies/integration: depends on FSI core structures (`fsi_master`, `fsi_slave`, `fsi_device`) and their topology metadata. This is the common observability layer above transport-specific masters.
- Risks/study notes: write/read result events memcpy raw transfer data into fixed `__u32` storage, so trace assumes small accesses; topology events are useful for discovery-state debugging rather than data-plane timing. Study this file before the transport-specific FSI master headers.
