# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_crtn.h

Source group: `group-003221-5a9d0dc9d788`
Grouped report: `Docs/researches/groups/group-003221-5a9d0dc9d788_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_crtn.h`
- Purpose: central prototype/header hub for lpfc internal routines; in this subset it mainly shows what `lpfc_bsg.c` is allowed to call and what BSG entry points it exports.
- Important symbols relevant to this work item:
  - Exported BSG-facing entry points: `lpfc_bsg_request`, `lpfc_bsg_timeout`, `lpfc_bsg_ct_unsol_event`, `lpfc_bsg_ct_unsol_abort`.
  - Core dependencies used by `lpfc_bsg.c`: mailbox issue/wait APIs, IOCB issue/prep/release APIs, node lookup/refcount helpers, DMA buffer alloc/free helpers, buffer-posting helpers, link/reset helpers, RAS helpers, congestion helpers, and diagnostic mailbox dump helpers.
  - `lpfc_idiag_mbxacc_dump_bsg_mbox` and related helpers indicate explicit diagnostic instrumentation around mailbox passthrough.
- Integration role:
  - Reveals that BSG code is deeply coupled to most lpfc subsystems: discovery, mailbox, IOCB transport, SLI3/SLI4 resource management, RAS, congestion, and NVMe-related infrastructure.
  - Serves as the compile-time seam between `lpfc_bsg.c` and the rest of the driver.
- Risks:
  - Very broad, monolithic declaration surface increases coupling and makes refactoring difficult.
  - Multiple subsystems expose low-level primitives directly, so misuse in BSG code can bypass higher-level invariants.
  - Duplicate/near-duplicate declarations exist (`lpfc_selective_reset` appears more than once), which is a maintenance smell.
- Study notes:
  - For BSG research, use this header as a dependency map: trace helpers from `lpfc_bsg.c` back to the subsystem families declared here rather than treating BSG as standalone logic.
