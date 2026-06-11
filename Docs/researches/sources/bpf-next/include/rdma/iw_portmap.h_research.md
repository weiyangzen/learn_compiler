# Research: sources/bpf-next/include/rdma/iw_portmap.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/iw_portmap.h`
- Purpose: declarations for iWARP port-mapping support and its netlink-facing callbacks.
- Important symbols: fixed-size name/address constants, `struct iwpm_dev_data`, `struct iwpm_sa_data`, and functions for pid registration, mapping add/remove/query, and netlink callback handlers.
- Dependencies: `linux/socket.h` and `linux/netlink.h`.
- Integration role: sits beside iWARP CM to manage translated/local/mapped socket addresses, presumably for userland coordination of mapped ports.
- Risks: the API is callback-heavy and address-copy-heavy; fixed-size character arrays make truncation and naming assumptions part of the contract. Error handling is encoded as small enum values rather than richer types.
- Study notes: this file is only declarations, so behavior must be understood from implementations elsewhere. The core concept is mapping between local/remote and “mapped” socket addresses.
