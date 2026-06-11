# Research: sources/bpf-next/arch/um/drivers/vector_kern.h

Source group: `group-000897-8b057a32112a`
Grouped report: `Docs/researches/groups/group-000897-8b057a32112a_research.md`

## `sources/bpf-next/arch/um/drivers/vector_kern.h`
Purpose: core data structures and flags for the vector network driver.

Important symbols/configuration: queue flags `VECTOR_RX`, `VECTOR_TX`, `VECTOR_BPF`, `VECTOR_QDISC_BYPASS`, `VECTOR_BPF_FLASH`; `struct vector_queue`; `struct vector_estats`; `struct vector_private` with NAPI, queue pointers, transport hooks, header buffers, BPF program, and state flags.

Dependencies/integration: included by `vector_kern.c` and `vector_transports.c`.

Risks/study notes: `vector_private` is the central contract between transport code and the generic datapath. Header sizing and `req_size` directly affect skb layout and offload behavior.
