# Research: sources/bcc/libbpf-tools/capable.h

Source group: `group-000065-ce71e1aac0ea`
Grouped report: `Docs/researches/groups/group-000065-ce71e1aac0ea_research.md`

## `sources/bcc/libbpf-tools/capable.h`
- Purpose/role: shared event and stack-key ABI for the capability tracer.
- Key points: `struct cap_event` holds PID/cap/TID/UID/audit/insetid/ret/comm, `struct key_t` ties a PID/TID pair to user/kernel stack IDs, and `enum uniqueness` defines deduplication modes. Study note: field naming is slightly nonstandard (`tgid` stored as `gid_t`), so consumers should trust layout, not semantic type names.
