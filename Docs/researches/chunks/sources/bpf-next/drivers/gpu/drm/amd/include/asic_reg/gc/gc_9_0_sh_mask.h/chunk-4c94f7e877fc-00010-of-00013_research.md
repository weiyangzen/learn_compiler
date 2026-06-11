## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

Partial view of an AMD GPU register bitfield mask header for GC 9.0 shader/graphics-core registers. The visible code is entirely preprocessor definitions mapping register fields to `__SHIFT` and `__MASK` constants, intended for low-level MMIO register composition/extraction in the AMD DRM driver.

Purpose:
- Provides bit positions and masks for GPU performance monitoring, RLC control/status, power gating, clock gating, UTCL1/UTCL2 translation controls, SRM/GPM command interfaces, and CGTS per-CU power/control registers.
- No executable logic appears in this chunk; it is ABI/hardware-interface metadata used by C code elsewhere.

Important symbol groups:
- `RLC_SPM_*`: streaming performance monitor setup, mux select, sample delay, segment/ring controls, interrupt status, and memory-client controls.
- `RLC_PERFMON_*`, `RLC_PERFCOUNTER*`, `RMI_PERFCOUNTER*`: performance-counter selection, modes, reset/control, IOV counter address/data fields.
- `ATC_L2_PERFCOUNTER*_CFG`, `MC_VM_L2_PERFCOUNTER*_CFG`: L2 and VM L2 perf-counter configuration fields with `PERF_SEL`, `PERF_SEL_END`, `PERF_MODE`, `ENABLE`, and `CLEAR`.
- `RLC_CNTL`, `RLC_STAT`, `RLC_SAFE_MODE`, `RLC_GPM_STAT`: core RLC enable, busy/status, safe-mode handshakes, power-state sequencing state.
- `RLC_PG_*`, `RLC_CGCG_*`, `RLC_CGTT_MGCG_OVERRIDE`: graphics power gating, clock gating/light sleep, delays, overrides, and 3D-specific variants.
- `RLC_SERDES_*`: read/write control, master masks, busy status, and indexed readback fields.
- `RLC_SRM_*`: save/restore memory controls, ARAM/DRAM address/data, GPM/RLCV commands, FIFO status, indexed control address/data registers.
- `RLC_GPM_UTCL1_*`, `RLC_SPM_UTCL1_*`, `RLC_PREWALKER_UTCL1_*`: UTCL1 controls, error capture, status, and prewalker trigger/address/size fields.
- `CGTS_*`: graphics clock/power state control registers, including repeated per-CU control macros such as `CGTS_CU0_SP0_CTRL_REG`, `CGTS_CU*_LDS_SQ_CTRL_REG`, `CGTS_CU*_TA_SQC_CTRL_REG`, and `CGTS_CU*_TD_TCP_CTRL_REG`.

Dependencies and integration:
- Depends only on the C preprocessor; no includes or types are visible in this chunk.
- These constants are meant to pair with register address definitions from adjacent AMD ASIC register headers and with driver helpers that shift/mask field values.
- The naming convention encodes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which allows shared register-write helpers to be used consistently across the AMDGPU driver.

Risks:
- Values are hardware ABI: incorrect masks or shifts can corrupt GPU register programming, causing hangs, bad power-management behavior, invalid perf counters, or VM/translation faults.
- Several registers include large `RESERVED_MASK` regions; callers must preserve or correctly zero reserved bits according to hardware requirements.
- Repeated per-CU `CGTS_*` definitions are highly mechanical; copy/paste or generator errors are plausible and hard to detect by normal compilation.
- The chunk starts and ends mid-file, including an incomplete trailing `CGTS_CU8_TA_SQC_CTRL_REG__TA_OVERRIDE__SHIFT` line, so file-level guards, provenance, generation comments, and subsequent definitions are not visible.

Study notes:
- Treat this file as generated hardware metadata, not handwritten algorithmic code.
- When using a field, apply the mask after shifting and preserve unrelated fields during read-modify-write.
- Compare field widths implied by masks before assigning values, especially for VMID, CU masks, counter IDs, timer delays, and command sizes.
- For debugging, group symbols by register prefix: `RLC_` for run-list/controller/power firmware paths, `RMI_`/`ATC_L2_`/`MC_VM_L2_` for perf/translation blocks, and `CGTS_` for clock-gating/power-state controls.
