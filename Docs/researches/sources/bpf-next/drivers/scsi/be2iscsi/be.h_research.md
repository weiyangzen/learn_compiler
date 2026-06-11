# Research: sources/bpf-next/drivers/scsi/be2iscsi/be.h

Source group: `group-003180-a59c6526dedd`
Grouped report: `Docs/researches/groups/group-003180-a59c6526dedd_research.md`

## `sources/bpf-next/drivers/scsi/be2iscsi/be.h`
Purpose: core internal definitions for queue management, DMA buffers, controller mailbox state, and bitfield packing helpers used across the `be2iscsi` driver.

Important symbols/configuration:
- Queue constants: `MCC_Q_LEN`, `MCC_CQ_LEN`, `MAX_MCC_CMD`, generation IDs `BE_GEN2/3/4`.
- `struct be_dma_mem`, `struct be_queue_info`: generic DMA-backed ring abstractions.
- Inline queue helpers: `MODULO`, `index_inc`, `queue_head_node`, `queue_tail_node`, `queue_head_inc`, `queue_tail_inc`.
- `struct be_eq_obj`, `struct be_mcc_obj`, `struct be_ctrl_info`: core event/MCC/control plane objects.
- AMAP helpers: `amap_mask`, `amap_set`, `amap_get`, `AMAP_SET_BITS`, `AMAP_GET_BITS`.
- Endian conversion helper: `swap_dws()` via `be_dws_cpu_to_le` / `be_dws_le_to_cpu`.

Dependencies:
- PCI, VLAN, irq-poll kernel headers.
- Pulls in protocol command layout via `#include "be_cmds.h"`.

Integration role:
- Shared plumbing layer between mailbox command code, IRQ/event code, and higher iSCSI logic.
- `be_ctrl_info` is the mailbox/MCC synchronization anchor: `mbox_lock`, `mcc_lock`, waitqueues, tag state, DMA buffers.

Risks:
- `MODULO()` assumes queue length is a power of two; misuse breaks indexing silently except for `WARN_ON`.
- AMAP macros depend on pseudo-struct layout and exact field sizes; they are compact but brittle.
- `queue_*_node()` does pointer arithmetic on `void *`, relying on kernel compiler behavior.

Study notes:
- Understand `be_queue_info` and MCC tag bookkeeping before reading `be_cmds.c`.
- AMAP pseudo-structures are not wire structs; they exist to compute bit offsets/masks.
