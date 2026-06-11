# Research: sources/bpf-next/include/linux/adb.h

Source group: `group-003740-b31128684163`
Grouped report: `Docs/researches/groups/group-003740-b31128684163_research.md`

## `sources/bpf-next/include/linux/adb.h`
- Purpose: kernel API for Apple Desktop Bus requests, device registration, and bus-driver hooks.
- Important symbols/configuration: `struct adb_request` packages outbound/inbound bytes, completion flags, callback, and queue linkage; `struct adb_driver` defines low-level controller operations; flags `ADBREQ_REPLY`, `ADBREQ_SYNC`, `ADBREQ_NOSEND`; notifier messages around powerdown and bus reset.
- Dependencies/integration: includes UAPI ADB definitions and exposes a global `blocking_notifier_head adb_client_list`.
- Risks: request state fields are mutable protocol/transport bookkeeping, so drivers and clients must respect ownership; legacy interface uses varargs for `adb_request()`, which is error-prone.
- Study notes: the split between handler registration (`adb_register`) and controller driver ops (`struct adb_driver`) is the key architectural boundary.
