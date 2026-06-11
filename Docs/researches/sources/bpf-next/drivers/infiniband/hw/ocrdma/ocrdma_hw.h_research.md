# Research: sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_hw.h

Source group: `group-002004-58cb2bb1fde9`
Grouped report: `Docs/researches/groups/group-002004-58cb2bb1fde9_research.md`

## `sources/bpf-next/drivers/infiniband/hw/ocrdma/ocrdma_hw.h`
Purpose: public hardware-layer header exposing low-level helpers and the verbs-facing mailbox API implemented in `ocrdma_hw.c`.

Important symbols/configuration:
- Endianness conversion helpers: `ocrdma_cpu_to_le32`, `ocrdma_le32_to_cpu`, `ocrdma_copy_cpu_to_le32`, `ocrdma_copy_le32_to_cpu`. They are no-ops on little-endian and per-word converters on big-endian.
- Doorbell mapping helper: `ocrdma_get_db_addr`.
- Exported lifecycle/verbs entrypoints: `ocrdma_init_hw`, `ocrdma_cleanup_hw`, `ocrdma_mbx_*`, `ocrdma_reg_mr`, `ocrdma_qp_state_change`, `ocrdma_flush_qp`, stats/service-level helpers.

Dependencies:
- Includes `ocrdma_sli.h`, so all mailbox/wire-format definitions flow through here.
- Depends on `struct ocrdma_dev` and related types from other driver headers.

Integration role:
- Serves as the interface between hardware-control code and the rest of the driver, especially verbs, stats, and main registration paths.
- Encapsulates endian/wire-format handling conventions that other code must honor before touching mailbox payloads.

Risks:
- The endian helpers assume lengths are multiples of 4 bytes.
- Header/API drift is possible: declarations such as `ocrdma_free_pd_range` and `ocrdma_query_config` are declared here, but visible implementations in the prompt do not match those names exactly.
- Because `ocrdma_sli.h` is pulled in directly, this header exposes many firmware ABI details transitively.

Study notes:
- Treat this as the boundary contract for `ocrdma_hw.c`.
- The missing/mismatched declarations are worth checking elsewhere in the repo; they may indicate stale prototypes or split implementations.
