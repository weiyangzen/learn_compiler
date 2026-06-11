# Research: sources/bpf-next/include/net/bluetooth/coredump.h

Source group: `group-003830-2514c8d86458`
Grouped report: `Docs/researches/groups/group-003830-2514c8d86458_research.md`

## `sources/bpf-next/include/net/bluetooth/coredump.h`
- Purpose: Bluetooth controller devcoredump state machine interface.
- Important symbols: `DEVCOREDUMP_TIMEOUT`; callback typedefs `coredump_t`, `dmp_hdr_t`, `notify_change_t`; `struct hci_devcoredump` with buffer pointers, skb queue, work items, and state enum (`IDLE`, `ACTIVE`, `DONE`, `ABORT`, `TIMEOUT`); registration/init/append/complete/abort APIs.
- Dependencies/integration: plugs into `struct hci_dev` via `hci_core.h` and conditionally compiles on `CONFIG_DEV_COREDUMP`.
- Risks/study notes: dual-mode API is important. Without `CONFIG_DEV_COREDUMP`, everything becomes inline `-EOPNOTSUPP` or no-op stubs, so callers must tolerate unsupported collection paths.
