# Research: sources/bpf-next/include/linux/nvme-rdma.h

Source group: `group-003793-afbbbfa5b306`
Grouped report: `Docs/researches/groups/group-003793-afbbbfa5b306_research.md`

## `sources/bpf-next/include/linux/nvme-rdma.h`
- Purpose: small wire-format header for NVMe/RDMA connection management.
- Important symbols/config: default port and queue-size constants, `enum nvme_rdma_cm_fmt`, reject/status codes with `nvme_rdma_cm_msg()`, and fixed-size connect request/reply/reject structs.
- Dependencies/integration: used by NVMe/RDMA connection setup logic to encode/decode RDMA CM private data.
- Risks/study notes: only a single format version is defined here; status decoding is helper-only, so any unrecognized wire value falls back to a generic string.
