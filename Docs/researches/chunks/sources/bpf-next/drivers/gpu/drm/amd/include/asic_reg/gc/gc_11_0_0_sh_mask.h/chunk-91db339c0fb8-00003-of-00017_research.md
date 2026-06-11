## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for the GC 11.0.0 graphics block. It defines C preprocessor macros for register field shifts and masks, using the consistent pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible portion contains only constants, no functions or executable logic.

Important areas covered in this chunk:

- SDMA fields for microcode access, F32 control, and performance counters:
  `SDMA0_PERFCNT_*`, `SDMA1_PERFCNT_*`, `SDMA*_PERFCOUNTER*_SELECT`, counter low/high result fields, and SDMA reset/status-related bits.
- GRBM fields for global graphics register bus management:
  `GRBM_STATUS`, `GRBM_STATUS2`, `GRBM_STATUS3`, per-shader-engine status registers `GRBM_STATUS_SE0` through `SE5`, read/write error reporting, soft reset bits, interrupt control, scratch registers, fence ranges, and power-control fields.
- CP fields for command processor diagnostics:
  `CP_CPC_STATUS`, `CP_CPF_STATUS`, `CP_BUSY_STAT`, stalled/busy status registers, ring read/write pointer fields, ROQ/STQ/MEQ thresholds and availability, debug index/data registers, privilege violation address registers, and command index/data fields.
- PA/VGT/GE fields for primitive assembly and geometry:
  FIFO depths, UTCL1 status/control, geometry rate controls, shader-array disable masks, GE status/control, PA clip/su status, and PA enhancement flags.
- SQ/SQC/LDS/SP fields for shader core control and diagnostics:
  cache configuration, arbitration, DSM/error injection controls, watchpoint address/control registers, indirect SQ access registers, and SQ command fields.
- SPI/SX shader interface fields:
  SX debug, SPI wave lifetime counters/limits/status, load-balancing counters, export/scoreboard buffer sizes, active wave counts, trap screen base/mask registers, and GPR minimum fields.
- TD/TA texture/data path fields at the end of the chunk:
  status, scratch, TA control, and `TA_CNTL_AUX` texture behavior/determinism-related flags.

Dependencies are implicit: this header is meant to be included by AMDGPU driver code that already knows the corresponding register addresses, likely from a paired offset header. These macros provide bit layout only; callers combine them with register read/write helpers elsewhere. The suffixes `L` and occasional `UL` make these constants usable in C integer expressions for 32-bit register manipulation.

Integration role: this file is ABI/binary-tooling relevant because each mask and shift encodes hardware contract details. Driver initialization, reset flows, performance counter setup, fault reporting, debug dumps, and low-level GPU bring-up code can depend on these exact bit positions.

Risks:

- Incorrect mask/shift values would silently program or decode the wrong hardware bits.
- Many registers have repeated patterns across instances, such as SDMA0/SDMA1 and `GRBM_STATUS_SE*`; copy/paste or generation errors are plausible and hard to detect by inspection alone.
- Some fields are marked `RESERVED`, `OBSOLETE`, `ECO_SPARE`, or debug/error-injection related. Using them outside documented flows could destabilize hardware.
- The chunk starts and ends mid-file, so include guards, provenance comments, paired address definitions, and later completion of `TA_CNTL_AUX` are not visible here.

Study notes:

- Treat this as generated hardware metadata, not hand-authored driver logic.
- Read macros in pairs: shift tells where a field starts, mask tells its width and location.
- Status registers are primarily for polling or diagnostics; control/reset/error-injection registers have side effects.
- To understand actual behavior, inspect call sites that reference these macros together with register address macros and MMIO access helpers.
