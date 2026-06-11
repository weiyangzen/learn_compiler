# Research: sources/bpf-next/drivers/infiniband/hw/irdma/type.h

Source group: `group-001993-8f6667264717`
Grouped report: `Docs/researches/groups/group-001993-8f6667264717_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/type.h`
- Purpose: central internal type and enum header for the iRDMA driver; it defines most hardware-facing structs, queue objects, stats containers, and service interfaces.
- Important symbols/configuration:
  - Global enums for page sizes, termination layers/errors, HW stat indices, feature IDs, queue/QP/CQ reserved IDs, and many control-path categories.
  - Core hardware/software structs: `irdma_sc_dev`, `irdma_sc_vsi`, `irdma_sc_qp`, `irdma_sc_cq`, `irdma_sc_cqp`, `irdma_pfpdu`, `irdma_sc_ah`, QoS/work-scheduler types, and CQP command union `cqp_info`.
  - Exposes function prototypes for CQ/QP/CQP/SRQ initialization and command submission.
- Dependencies:
  - Pulls in `osdep.h`, `irdma.h`, `user.h`, `hmc.h`, `uda.h`, `ws.h`, `virtchnl.h`.
  - Many later files depend on the struct layout here for direct field access.
- Integration role:
  - This is the internal ABI for the driver’s subsystems: queue management, QoS, AH/UD state, stats gathering, and PUDA/IEQ partial packet state all meet here.
  - `struct irdma_pfpdu` is the key shared state between generic QP state and PUDA IEQ handling.
- Risks:
  - Very high coupling: many modules reach directly into deep struct fields, so layout/semantic changes are broad-impact.
  - Several structs embed hardware shadow areas, DMA addresses, and MMIO pointers; misuse has direct device-facing consequences.
  - Reserved-ID enums and stat-index enums are effectively ABI with hardware/firmware and must stay synchronized.
- Study notes:
  - For PUDA/IEQ work, focus on `irdma_sc_dev`, `irdma_sc_vsi`, `irdma_sc_qp`, `irdma_sc_cq`, and `irdma_pfpdu`.
  - For command submission, `cqp_info` shows the driver’s common command envelope.
