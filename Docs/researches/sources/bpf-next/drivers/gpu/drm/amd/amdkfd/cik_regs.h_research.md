# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cik_regs.h

Source group: `group-001367-c8fa83507eb0`
Grouped report: `Docs/researches/groups/group-001367-c8fa83507eb0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/cik_regs.h`

- Purpose: register-field and queue-control macro definitions for CIK KFD programming.
- Important symbols: memory-base helpers (`PRIVATE_BASE`, `SHARED_BASE`, `PTR32`), MQD/queue flags (`DEFAULT_CP_HQD_PERSISTENT_STATE`, `MQD_CONTROL_PRIV_STATE_EN`, `IB_ATC_EN`, `PQ_ATC_EN`, `NO_UPDATE_RPTR`, `DOORBELL_OFFSET`, `DOORBELL_EN`, `PRIV_STATE`, `KMD_QUEUE`, `AQL_ENABLE`), scheduling helpers (`QUANTUM_*`, `RPTR_BLOCK_SIZE`, `MIN_AVAIL_SIZE`), and `GRBM_GFX_INDEX`.
- Dependencies: pure macro header, meant to be consumed by KFD queue/MQD setup code.
- Integration role: provides the bit-level programming vocabulary for constructing queue descriptors and hardware queue configuration on CIK.
- Risks: all semantics are encoded as raw shifts and constants, so call sites must compose them correctly; these macros are effectively part of the queue ABI between KFD and GPU hardware.
- Study notes: read it together with MQD and queue-manager code. The macros are short, but they define the assumptions KFD makes when programming queue state.
