# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc36f.h

Source group: `group-001731-899e9ac36c0b`
Grouped report: `Docs/researches/groups/group-001731-899e9ac36c0b_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvhw/class/clc36f.h`
- Purpose: low-level control class for memory barriers, TLB invalidation/replay cancel, L2 maintenance, access-counter clearing, semaphores, and non-stall interrupts.
- Important symbols: `NVC36F_MEM_OP_[A-D]` define a multi-word memory-operation protocol, with targeted/global invalidate addressing, PDB selection, replay/ack modes, page-table-level scope, and final operation opcode in `MEM_OP_D`; `NVC36F_SEM_*` exposes 32/64-bit semaphore acquire/release/reduction operations.
- Dependencies/configuration: `MEM_OP_D` explicitly depends on preceding `MEM_OP_A-C`; consumers must issue these methods in sequence and choose fields compatible with the selected operation.
- Integration role: this header is closer to GPU MMU/cache management than rendering or display; it is critical ABI for UVM-style invalidation and synchronization flows.
- Risks/study notes: many bitfields are context-sensitive and share positions across different sub-operations. The comments are important: they explain generation drift from older `MEM_OP_A/B` meanings. Study method ordering and operation-specific field relevance before using these constants.
