# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_0_sh_mask.h

Source group: `group-001528-545f8b204993`
Grouped report: `Docs/researches/groups/group-001528-545f8b204993_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_0_sh_mask.h`
Purpose: bitfield schema for SDMA0 4.0 registers. For each register field it defines `__SHIFT` and `__MASK` macros used to pack/unpack values.

Important symbols/configuration: it covers both simple control bits (`CNTL`, `FREEZE`, `POWER_CNTL`) and dense status/VM structures (`STATUS_REG*`, `UTCL1_*`, `GPU_IOV_VIOLATION_LOG`). It also describes register-classification bitmaps like `CONTEXT_REG_TYPE*` and `PUB_REG_TYPE*`, which appear to mark which registers belong to save/restore or public-access classes. Queue-specific fields repeat across `GFX_*`, `PAGE_*`, `RLC0_*`, and `RLC1_*`, confirming shared ring-buffer semantics.

Dependencies: semantically tied to the 4.0 offset/default headers. Driver code would combine these macros with register reads/writes and typical C bit operations.

Integration role: this is the decode/encode layer for SDMA programming. Without it, the offset table only gives addresses; with it, the driver can set VMIDs, enable rings, configure doorbells, inspect idle/fault state, and interpret perf/error counters.

Risks: reserved-field macros are present throughout; writing them incorrectly can destabilize hardware. Some fields span large portions of a register, so callers must mask carefully. The duplication across queue families can hide subtle divergence if one block ever changes and others do not.

Study notes: for behavior analysis, start with `SDMA0_CNTL`, `SDMA0_STATUS_REG`, `SDMA0_UTCL1_*`, and the ring-control families (`*_RB_CNTL`, `*_IB_CNTL`, `*_DOORBELL`, `*_PREEMPT`). Those expose the core execution, VM, and scheduling model.
