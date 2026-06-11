# Research: sources/bpf-next/drivers/infiniband/hw/irdma/uda_d.h

Source group: `group-001993-8f6667264717`
Grouped report: `Docs/researches/groups/group-001993-8f6667264717_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/uda_d.h`
- Purpose: hardware descriptor and bitfield definition header for UDA queue, AH, multicast, and qhash WQE layouts.
- Important symbols/configuration:
  - Packet/header encoding constants like `IRDMA_E_UDA_SQ_L4T_*`, `IRDMA_E_UDA_SQ_IIPT_*`.
  - QP SQ fields such as `IRDMA_UDA_QPSQ_MACLEN`, `IRDMA_UDA_QPSQ_IIPT`, `IRDMA_UDA_QPSQ_AHIDXVALID`.
  - AH CQP fields `IRDMA_UDA_CQPSQ_MAV_*`.
  - Multicast context and multicast CQP fields `IRDMA_UDA_MGCTX_*`, `IRDMA_UDA_CQPSQ_MG_*`.
- Dependencies:
  - Reuses some generic QP context masks via aliases like `IRDMA_UDAQPC_RQSIZE IRDMAQPC_RQSIZE`.
- Integration role:
  - Acts as the binary layout contract for `uda.c` and parts of `puda.c` that emit UDA/PUDA WQEs.
- Risks:
  - This file is effectively hardware ABI. Any incorrect mask/shift affects device programming directly.
  - A suspicious symbol exists: `IRDMA_UDA_CQPSQ_QHASH_` is incomplete-looking and should be treated carefully if referenced elsewhere.
- Study notes:
  - Keep this open while reading WQE packing code; most “magic” fields in `uda.c` and `puda.c` resolve here.
