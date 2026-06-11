# Research: sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_qmr.c

Source group: `group-002473-c9ac1811228c`
Grouped report: `Docs/researches/groups/group-002473-c9ac1811228c_research.md`

## `sources/bpf-next/drivers/net/ethernet/ibm/ehea/ehea_qmr.c`
Queue and memory-region resource manager for eHEA.

- Purpose: allocates queue backing memory, registers it with firmware, creates/destroys CQ/EQ/QP objects, builds the busmap/MR view of system RAM, and fetches error data.
- Important symbols: `hw_queue_ctor/dtor`, `ehea_create/destroy_{cq,eq,qp}`, `ehea_create_busmap`, `ehea_map_vaddr`, `ehea_reg_kernel_mr`, `ehea_gen_smr`, `ehea_error_data`.
- Dependencies: memory-management APIs, hypervisor wrappers, queue/MR definitions from `ehea_qmr.h`.
- Integration role: resource backend used by `ehea_main.c` for all queue/MR lifecycle work.
- Risks:
  - Busmap maintenance is complex: valid/invalid section flags are rebuilt into contiguous virtual bus addresses, and correctness depends on section-based assumptions (`EHEA_SECTSIZE`, hugepage filtering).
  - `ehea_update_busmap()` increments/decrements `ehea_mr_len` per section; misuse or repeated updates on the same section would skew MR length.
  - Forced resource free is used as recovery fallback after `H_R_STATE`, which is robust but indicates state mismatch is expected.
- Study notes: the driver maps physical memory into a synthetic contiguous address space starting at `EHEA_BUSMAP_START`, then registers that virtual bus view as the kernel MR for DMA/reference by queue entries.
