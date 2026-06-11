# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_4_2_sh_mask.h

Source group: `group-001521-ac28f973e6be`
Grouped report: `Docs/researches/groups/group-001521-ac28f973e6be_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/oss/osssys_4_4_2_sh_mask.h`
Purpose: macro-only register field description header for the `osssys_4_4_2` IH/SEM block. It defines bit `__SHIFT` and `__MASK` constants for programming and decoding register values, especially the interrupt handler (IH) rings, cookies, PASID/VMID lookup tables, flood/drop controls, virtualization state, and memory/power controls.

Important symbols/configuration:
- `IH_VMID_*_LUT` and `IH_VMID_*_LUT_MM`: 16-entry PASID lookup tables, each exposing a 16-bit `PASID`.
- `IH_COOKIE_0..7`: packed interrupt metadata, including `CLIENT_ID`, `SOURCE_ID`, `RING_ID`, `VM_ID`, timestamp pieces, PASID, and wide `CONTEXT_ID` fragments.
- `IH_RB_*`, `IH_RB_*_RING1`: ring-buffer control/base/read/write pointer fields. `IH_RB_CNTL` includes enable, size, writeback, overflow, interrupt enable, memory attributes (`MC_SWAP`, `MC_VMID`, `MC_SPACE`).
- `IH_CNTL`, `IH_CNTL2`, `IH_STATUS`: global control/status for timers, FIFO highwater, ECC/FED enables, idle/full/overflow indicators, and memory power-gated status bits.
- Diagnostic and policy registers: `IH_PERFMON_*`, `IH_DSM_MATCH_*`, `IH_LIMIT_INT_RATE_CNTL`, `IH_INT_FLOOD_*`, `IH_STORM_CLIENT_LIST_CNTL`, `IH_INT_DROP_*`.
- Virtualization/security-facing fields: `IH_ACTIVE_FCN_ID`, `IH_VIRT_RESET_REQ`, `IH_CLIENT_CFG*`, `IH_CID_REMAP_*`, `IH_GPU_IOV_VIOLATION_LOG*`, `IH_COOKIE_REC_VIOLATION_LOG`, `IH_CHICKEN`.

Dependencies:
- Pure preprocessor header; meant to be consumed with matching register offset headers and driver code that composes register values via shifts/masks.
- Naming shows tight coupling to a specific hardware/IP revision (`4_4_2`); consumers must pair it with the correct ASIC generation.

Integration role:
- Serves as ABI-like hardware documentation embedded in code. Driver MMIO paths will use these macros to build register writes and extract status/interrupt data without hardcoded literals.
- The repeated ring and VF status definitions suggest this header underpins interrupt delivery, virtualization isolation, and debug/telemetry flows.

Risks:
- Wrong revision pairing is high-risk: same register names across ASIC versions can have different layouts.
- Many fields are reserved or packed across multiple words; incorrect masking/shifting can silently corrupt interrupt metadata or power/virtualization controls.
- The `L`-suffixed masks assume C integer semantics; careless casting/sign handling around top-bit masks like `0x80000000L` can cause bugs in mixed-width code.

Study notes:
- Read this as a field dictionary, not executable logic.
- Group learning around domains: PASID/VMID lookup, cookie decoding, ring-buffer operation, flood/drop policy, virtualization/IOV logs, and power/clock control.
- When tracing a driver path, map each register write/read to these macros first; that reveals the intended hardware contract quickly.
