# Research: sources/bpf-next/include/linux/nvme-tcp.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/nvme-tcp.h`
- Purpose: defines NVMe/TCP protocol PDUs, constants, and enums.
- Important symbols/config: discovery/admin constants, digest/TLS enums, fatal error statuses, PDU types/flags, common `struct nvme_tcp_hdr`, init-connection/request/response/terminate/command/response/r2t/data PDUs, and `union nvme_tcp_pdu`.
- Dependencies/integration: depends on `linux/nvme.h`; used by NVMe/TCP host/target implementations for wire-format parsing and construction.
- Risks/study notes: protocol structs are layout-sensitive; `NVME_TCP_FES_R2T_LIMIT_EXCEEDED` and `NVME_TCP_FES_DATA_LIMIT_EXCEEDED` share value `0x05`, so error interpretation depends on context.
