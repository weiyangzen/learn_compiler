# Research: sources/bpf-next/include/uapi/rdma/erdma-abi.h

Source group: `group-003886-a978a0396c70`
Grouped report: `Docs/researches/groups/group-003886-a978a0396c70_research.md`

## `sources/bpf-next/include/uapi/rdma/erdma-abi.h`
Alibaba ERDMA ABI is intentionally small: CQ/QP create request/response payloads and alloc-context response fields for doorbell bases. Dependencies are only `<linux/types.h>`. Integration role is a minimal provider-private supplement to generic verbs, with the main risk being that sparse documentation leaves semantics attached mostly to field names (`db_record_va`, `qbuf_va`, `sdb/rdb/cdb`), so callers must match kernel expectations exactly.
