# Research: sources/bpf-next/include/linux/olpc-ec.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/olpc-ec.h`
- OLPC embedded-controller command and driver contract header.
- Important symbols/config: command constants (`EC_FIRMWARE_REV`, `EC_SCI_QUERY`, etc.), SCI-source bit masks, `struct olpc_ec_driver`, and exported command/wakeup/query helpers. Real implementation is behind `CONFIG_OLPC_EC`.
- Dependencies/integration: ties platform drivers to a single EC backend via register/callback hooks and exposes sleep/wakeup coordination.
- Risks/study notes: command numbers and SCI bit definitions are hardware ABI. Stub support is partial: `olpc_ec_cmd()` returns `-ENODEV`, but some wakeup helpers are no-ops and only `olpc_ec_wakeup_available()` reports false.
