# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_7_0_0_sh_mask.h

Source group: `group-001524-86531588720b`
Grouped report: `Docs/researches/groups/group-001524-86531588720b_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_7_0_0_sh_mask.h`

- Purpose: bitfield definition companion for the 7.0.0 OSSSYS/IH register block. Each register field gets `__SHIFT` and `MASK` macros, enabling manual pack/unpack of 32-bit MMIO values.
- Important symbols/configuration:
  - VMID LUT entries expose `PASID` fields only, matching the lookup-table purpose.
  - `IH_COOKIE_[0..7]` define interrupt metadata packing: client/source/ring/VMID, timestamps, PASID source, and multiword context ID fragments.
  - `IH_RB_CNTL`, `IH_RB_WPTR`, `IH_DOORBELL_*`, `IH_CNTL`, and `IH_STATUS` define the operational interrupt ring controls and state flags.
  - Flood/drop/protection logic is explicit in `IH_INT_FLOOD_*`, `IH_INT_DROP_*`, `IH_CLIENT_CREDIT_ERROR`, `IH_CREDIT_STATUS`, `IH_CHICKEN`, and `IH_GPU_IOV_VIOLATION_LOG*`.
  - Virtualization and client routing show up in `IH_ACTIVE_FCN_ID`, `IH_VIRT_RESET_REQ`, `IH_CLIENT_CFG*`, `IH_CID_REMAP_*`, `IH_DSM_MATCH_*`.
- Dependencies: field names presume the register names from the matching 7.0.0 offset header. Callers must combine these macros with read/modify/write helpers; the header itself provides no field-construction macros or inline functions.
- Integration role: this file is the semantic layer for the numeric addresses. It defines how driver code interprets ring fullness, overflow, credit return, VF ownership, power-gating state, and interrupt filtering policies.
- Risks: all semantics are encoded as raw constants, so misuse is easy:
  - several fields split one logical value across registers (`TIMESTAMP`, `CONTEXT_ID`, drop-match context ID)
  - `MASK` values are pre-shifted and must not be shifted again
  - many status bits are sticky/clear-style control fields by naming, but this file alone does not state write semantics
  - similarly named ring0/ring1 fields can be confused during bring-up or debug
- Study notes: read this alongside the offset header and trace one path end to end: configure `IH_RB_CNTL`/base/writeback, inspect `IH_STATUS`/`IH_RB_STATUS`, then examine filtering/flood controls. The cookie fields are especially useful for understanding what metadata the hardware emits per interrupt.
