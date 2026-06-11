# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_offset.h

Source group: `group-001493-4cada9c06d30`
Grouped report: `Docs/researches/groups/group-001493-4cada9c06d30_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_3_0_0_offset.h`

Purpose: auto-generated-style register offset map for AMD `mmhub` 3.0.0 hardware blocks. It provides preprocessor constants for MMIO register addresses and companion `*_BASE_IDX` values, so driver code can form register accesses without hardcoding numeric offsets inline.

Important symbols/configuration:
- `regDAGB0_*` and `regDAGB1_*`: dense offset tables for two DAGB slices, covering read/write client slots (`RDCLI*`, `WRCLI*`), credit control, VC control, pending-state/status registers, SDP controls, fatal-error reporting, and perf counters.
- `regPCTL_*`: power/control block registers for deep sleep, slice busy state, register-engine RAM access, save/restore ranges, and perf/status.
- `regMMMC_VM_MX_L1_*`, `regMM_ATC_L2_*`, `regMMVM_*`, `regMMUTCL2_*`, `regMML2TLB_*`: offsets for L1/L2 TLBs, ATC L2, VM context tables, invalidation engines, protection fault handling, aperture/address-space setup, translation assist, and performance counters.
- Address block comments plus base addresses (`mmhub_dagbdec` at `0x68000`, `mmhub_pctldec` at `0x68e00`, etc.) document register clustering; the macros themselves hold per-block offsets, not full physical addresses.
- Every visible `*_BASE_IDX` is `0`, implying callers likely use a common index or bank-selection mechanism defined elsewhere.

Dependencies:
- Pure header with `#define` constants and an include guard; no types, functions, or inline logic.
- Intended to be consumed by other AMDGPU/MMHUB register-definition headers and low-level register access code that combines these offsets with field masks/shifts from separate headers.

Integration role:
- Forms part of the hardware ABI layer between driver code and the MMHUB 3.0.0 register file.
- Supports several functional areas visible from naming alone: memory-client arbitration, VM context programming, invalidate/ack sequencing across 18 invalidate engines, page-table aperture setup, fault capture, virtualization/per-VF FB partitioning, and performance instrumentation.

Risks:
- This file is mechanically repetitive; manual edits are high-risk because a single wrong offset silently targets the wrong register.
- Names are close but semantically distinct (`*_REQ`, `*_ACK`, `*_SEM`; `*_LO32` vs `*_HI32`; context-specific page-table base/start/end registers), so misuse in call sites is easy.
- Because offsets are partial to an address block, treating them as absolute MMIO addresses would be incorrect.
- Reserved gaps and missing sequence numbers inside some blocks mean consumers should not assume continuity or derive registers algorithmically unless the hardware spec explicitly allows it.

Study notes:
- Read by block, not linearly: DAGB, PCTL, L1 TLB, ATC L2, VM L2, shared VM space, and L2 TLB/perf blocks each represent separate MMHUB subunits.
- The `MMVM_CONTEXT[0-15]_*` sets expose the VMID-scaled programming surface: control plus base/start/end page-table address triplets.
- The invalidate-engine groups are organized as `SEM`, `REQ`, `ACK`, then address-range pairs for engines `0..17`; that layout is useful when tracing TLB invalidation flows.
- Fault-handling registers are concentrated under `regMMVM_L2_PROTECTION_FAULT_*` and translation-fault/assist registers under `regMMUTC_*` / `regMMUTCL2_*`.
