# Research: sources/bpf-next/drivers/scsi/elx/efct/efct_hw.h

Source group: `group-003196-b74fead65498`
Grouped report: `Docs/researches/groups/group-003196-b74fead65498_research.md`

## `sources/bpf-next/drivers/scsi/elx/efct/efct_hw.h`
Purpose: public hardware-layer definitions for EFCT. It declares sizing constants, queue/IO structs, state enums, callback types, and the exported hardware API.

Important symbols/configuration:
- Device constants: `EFCT_VENDOR_ID`, `EFCT_DEVICE_LANCER_G6/G7`.
- Queue sizing/tuning: `EFCT_HW_RQ_*`, `EFCT_HW_MAX_*`, `EFCT_HW_WQEC_SET_COUNT`, `EFCT_HW_EQ_DEPTH`, `EFCT_HW_MQ_DEPTH`.
- Core enums: `efct_cmd_opts`, `efct_hw_reset`, `efct_hw_io_type`, `efct_hw_io_state`, `efct_hw_port`, `efct_hw_state`.
- Central structs:
  - `struct efct_hw`: adapter-global state, queue arrays, hashes, DMA areas, IO pools, stats, link state.
  - `struct efct_hw_io`: per-XRI object with refcount, WQE buffer, SGL state, callbacks, abort bookkeeping.
  - `struct hw_eq/cq/mq/wq/rq`: software wrappers around SLI4 queues.
  - `struct reqtag_pool` and `struct hw_wq_callback`: request tag indirection for WQ completions.
- Exported API covers setup/init/reset/teardown, queue processing, IO alloc/send/abort, RX sequence free, stats, send-frame, and BLS/ELS/CT helpers.

Dependencies:
- Pulls in `../libefc_sli/sli4.h`, so most ABI-visible types are shaped by the SLI4 library.
- Forward declarations for `struct efct`, `struct efc`, queue wrappers, and Linux kernel primitives.

Integration role:
- Defines the contract consumed by queue management, unsolicited frame handling, SCSI transport, and xport/device setup.

Risks:
- Large shared structs make cross-file invariants implicit; many fields are mutated from multiple source files.
- Header exposes internal lifecycle helpers like `efct_hw_io_free_internal()`, increasing coupling.
- Typo-like names (`EFCT_HW_HOSY_STAT_RX_P_BSY_COUNT`) signal API rough edges and potential maintenance confusion.

Study notes:
- `struct efct_hw` and `struct efct_hw_io` are the key maps for understanding the rest of subset A.
- The queue wrappers model topology: `EQ -> CQ -> {MQ,WQ,RQ}`; `hw_rq_lookup[]` bridges raw RQ indices back to logical `hw_rq`.
