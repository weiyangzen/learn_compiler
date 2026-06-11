# Research: sources/bpf-next/include/uapi/linux/if_eql.h

Source group: `group-003871-7bd4cbe62564`
Grouped report: `Docs/researches/groups/group-003871-7bd4cbe62564_research.md`

## `sources/bpf-next/include/uapi/linux/if_eql.h`
Purpose: Equalizer load-balancer ioctl API for serial interfaces.
Important symbols: defaults (`EQL_DEFAULT_*`), ioctls `EQL_ENSLAVE` through `EQL_SETMASTRCFG`, and config/request structs `master_config_t`, `slave_config_t`, `slaving_request_t`.
Dependencies/integration: Uses `SIOCDEVPRIVATE` ioctls and `HZ` without local includes, implying dependence on inclusion context/kernel UAPI environment.
Risks/study notes: The use of `HZ` in UAPI-visible defaults is unusual and potentially libc-hostile if included standalone. This is a small, legacy interface.
