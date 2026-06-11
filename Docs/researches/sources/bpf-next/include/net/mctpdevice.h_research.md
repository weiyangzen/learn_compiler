# Research: sources/bpf-next/include/net/mctpdevice.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/mctpdevice.h`
Purpose: MCTP network-device registration and per-device state. Key symbols are `struct mctp_dev`, `struct mctp_netdev_ops`, and registration/refcount/key-lifecycle APIs. Dependencies are netdevice, refcount, list, and the MCTP physical-binding enum; integration role is the device-facing half of the MCTP stack, letting link drivers participate in flow tracking and address ownership. Risks/study notes: address arrays are only modified under RTNL and read under `addrs_lock`; device refs are explicit and must pair `mctp_dev_hold/put`.
