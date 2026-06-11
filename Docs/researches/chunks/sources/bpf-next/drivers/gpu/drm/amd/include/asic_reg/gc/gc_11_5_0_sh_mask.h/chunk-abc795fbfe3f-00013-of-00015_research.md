## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`

This chunk is a generated-style bitfield definition header for AMD GC 11.5.0 GPU registers. It contains only preprocessor constants: per-register `__SHIFT` and `__MASK` macros used to pack/unpack 32-bit MMIO register fields. The visible portion spans multiple hardware address blocks, notably RLC control/state, PF/VF-facing RLC registers, and GFX power/clock-gating controls.

- **Purpose**
  - Encodes the hardware register contract for GC 11.5.0 at bit granularity.
  - Lets C code manipulate fields without hardcoding literals, especially for RLC firmware control, power gating, interrupt routing, doorbells, residency counters, UTCL1 fault/status reporting, and fine-grained clock-gating overrides.

- **Important symbols / configuration**
  - **RLC power-gating and status:** `RLC_DYN_PG_REQUEST`, `RLC_PG_DELAY`, `RLC_MAX_PG_WGP`, `RLC_AUTO_PG_CTRL`, `RLC_STATIC_PG_STATUS`, `RLC_GPM_STAT`.
  - **SERDES and SRM/GPM command path:** `RLC_SERDES_*`, `RLC_SRM_*`, `RLC_SRM_GPM_COMMAND`, `RLC_SRM_GPM_ABORT`.
  - **UTCL1 control and fault capture:** `RLC_GPM_UTCL1_CNTL_*`, `RLC_SPM_UTCL1_CNTL`, `RLC_UTCL1_STATUS*`, `RLC_*_UTCL1_ERROR_*`.
  - **Shader/profile telemetry:** `RLC_SPP_*` macros cover enable bits, stop/start conditions, SSF thresholds, profiling info, CAM access, PVT counters, stall/reset state.
  - **Doorbells / interrupt plumbing:** `RLC_RLCP_DOORBELL_*`, `RLC_XT_DOORBELL_*`, `RLC_CPAXI_DOORBELL_MON_*`, `RLC_GFX_IH_CLIENT_*`, `RLC_PACE_*`, `RLC_CP_EOF_INT*`, `RLC_SPARE_INT_*`.
  - **SMU/RLCV/IMU handshake and boot:** `RLC_RLCV_SAFE_MODE`, `RLC_SMU_SAFE_MODE`, `RLC_SMU_MESSAGE*`, `RLC_SMU_COMMAND`, `RLC_SMU_ARGUMENT_*`, `RLC_IMU_BOOTLOAD_*`, `RLC_IMU_RESET_VECTOR`.
  - **Power/clock gating block (`gc_pwrdec`):** many `CGTT_*`, `GFX_ICG_*`, `SQ_*`, `ICG_*`, `TA_*`, `DB_CGTT_*` registers define per-block enable, delay, hysteresis, and override bits for graphics pipeline subunits.

- **Dependencies**
  - Compile-time dependency only: these macros need consumer code that reads/writes 32-bit registers and applies masks/shifts.
  - Practically coupled to matching register-offset definitions and to ASIC-specific driver code choosing the correct `gc_11_5_0` header.
  - No functions, structs, or runtime logic are present in this chunk.

- **Integration role**
  - Serves as low-level ABI/tooling data between driver code and the GPU’s register map.
  - Likely used by command submission, power management, interrupt handling, firmware/RLC coordination, and debug/telemetry code paths.
  - The visible `addressBlock` comments partition the register families and help higher-level code map features to hardware blocks.

- **Risks**
  - Hardware-version specificity is critical: using GC 11.5.0 masks against another ASIC revision can silently program wrong bits.
  - Many registers expose reserved fields; callers must preserve/clear them correctly.
  - Several registers are full-width `0xFFFFFFFFL` fields, so correctness depends entirely on using the right register name.
  - Handshake/status registers (`*_BUSY`, `*_ACK`, `*_RESPONSE`, `*_VALID`) imply sequencing requirements that are not documented here.
  - This is a partial chunk: the file begins mid-stream and ends mid-macro (`GFX_ICG_GL2A_CTRL__CLIENT0_OVERRIDE_MASK` onward is truncated), so it should not be treated as a complete register inventory.

- **Study notes**
  - Read this header by subsystem, not linearly: RLC power management, RLC/SMU messaging, interrupt/doorbell flow, then `gc_pwrdec` clock-gating controls.
  - Repeated naming patterns are meaningful: `__SHIFT` + `__MASK`, `_CTRL` vs `_STAT`, `_ADDR/_DATA`, `_LO/_HI`, `_LSB/_MSB`, `_ENABLE/_ACK/_OVERFLOW`.
  - The `gc_pwrdec` section is especially dense; it is effectively a catalog of manual clock-gating override knobs for many GFX sub-blocks.
