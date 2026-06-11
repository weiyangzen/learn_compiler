# Research: sources/bpf-next/drivers/infiniband/hw/efa/efa.h

Source group: `group-001977-ccdb3bc62532`
Grouped report: `Docs/researches/groups/group-001977-ccdb3bc62532_research.md`

## `sources/bpf-next/drivers/infiniband/hw/efa/efa.h`
- Purpose: top-level EFA driver interface/struct header for verbs-facing device, CQ/QP/MR/PD/AH/ucontext objects, IRQ bookkeeping, stats, and exported function prototypes.
- Key symbols/configuration: `struct efa_dev`, `efa_ucontext`, `efa_pd`, `efa_mr`, `efa_cq`, `efa_qp`, `efa_ah`, `efa_eq`, and atomic stats fields like `create_qp_err`, `mmap_err`, `keep_alive_rcvd`.
- Dependencies/integration: pulls in `rdma/efa-abi.h`, RDMA verbs, PCI, and `efa_com_cmd.h`; provides the object model that `efa_verbs.c` and `efa_main.c` will implement around the communication layer from `efa_com.c`.
- Risks/study notes: user mappings are first-class, with explicit `rdma_user_mmap_entry *` members on CQ/QP objects; CQ interrupt-enabled objects are indexed in `cqs_xa`; comments explicitly warn to use only `atomic64` for stats.
