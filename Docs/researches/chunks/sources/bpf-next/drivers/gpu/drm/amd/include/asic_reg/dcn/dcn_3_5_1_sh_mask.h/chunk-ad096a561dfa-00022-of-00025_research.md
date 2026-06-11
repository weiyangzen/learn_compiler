## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

Partial view of a generated AMD DCN 3.5.1 ASIC register shift/mask header. This chunk defines C preprocessor constants for bitfield positions (`__SHIFT`) and masks (`_MASK`) used by AMDGPU display code to read, write, and update memory-mapped hardware registers safely.

Important visible register groups include:

- **Azalia / HDA audio controller fields**: `AZCONTROLLER1_*`, `GLOBAL_CAPABILITIES`, `GLOBAL_CONTROL`, `INTERRUPT_CONTROL`, `INTERRUPT_STATUS`, CORB/RIRB DMA ring pointers, immediate command interfaces, stream payload capability, wall clock aliases, and audio clock/power controls.
- **Display clock generator / DCCG fields**: `DCE_VERSION`, `DCCG_GATE_DISABLE_CNTL*`, `SYMCLK*`, `PHY*SYMCLK*`, `DSCCLK_DTO_CTRL`, `DPPCLK_CTRL`, and related clock gate-disable masks.
- **DMCUB / DMU fields**: `DMCUB_RBBMIF_SEC_CNTL`, `DMCUB_SMU_INTERRUPT_CNTL`, `DMCUB_INTERRUPT_STATUS`, `DMCUB_SEC_CNTL`, scratch registers `DMCUB_SCRATCH16` through `DMCUB_SCRATCH23`, low-power and clock-stop controls.
- **Power-gating and interrupt fields**: `DOMAIN22` through `DOMAIN25` power config/status, `DCPG_INTERRUPT_STATUS_3`, `DCPG_INTERRUPT_CONTROL_2/3`, and interrupt destination/status continuation registers.
- **DCHUBBUB / memory arbitration fields**: QoS force controls, p-state/uclk/fclk watermark registers A-D, user retraining controls, MALL status/control, SDPIF security/noalloc/rate-limit fields.
- **HUBP/HUBPREQ/HUBPRET pipeline fields**: repeated blocks for `HUBP0` through `HUBP3`, including clock gating, VM page config, MALL config/status, debug fields, UCLK p-state force, request status registers, and vblank read-line limits.
- **DPP and MPCC color pipeline fields**: `DPP_TOP0` through `DPP_TOP3` clock gating, `MPCC*_MPCC_MOVABLE_CM_LOCATION_CONTROL`, and large `MPCC_MCM0` / beginning of `MPCC_MCM1` blocks for shaper LUTs, 3D LUTs, 1D LUTs, region tables, offsets, scales, and memory power control.

The constants encode ABI-level hardware knowledge: consumers must combine a field value with the matching shift and mask for register programming. Most definitions follow the pattern:

```c
#define REGISTER__FIELD__SHIFT 0x...
#define REGISTER__FIELD_MASK   0x...L
```

Dependencies are implicit rather than expressed in this chunk: this header is intended to be included by AMD display driver code that has register addresses elsewhere and helper macros/functions for masked register access. The file itself contains no functions, types, includes, or runtime logic in the visible range.

Integration role: this is a low-level hardware contract layer between the driver and DCN 3.5.1 display/audio blocks. Higher-level code likely uses these names to avoid hard-coded bit arithmetic when configuring clocks, interrupts, DMCUB security, HUBP memory behavior, MALL usage, power gates, and color-management LUT programming.

Risks:

- Since this is register metadata, incorrect masks or shifts can cause silent hardware misconfiguration, display hangs, bad power behavior, broken audio, or security-level mistakes.
- Repeated per-instance blocks (`HUBP0`-`HUBP3`, `DPP_TOP0`-`DPP_TOP3`, `MPCC_MCM0/1`) invite copy/paste or generation errors; consistency matters.
- Some field names contain repeated `_MASK_MASK` suffixes, e.g. interrupt mask fields and LUT write-enable masks. This appears intentional naming from register field names plus macro suffix, but is easy to misuse.
- The chunk starts and ends mid-file, so include guards, provenance comments, address definitions, and the completion of `MPCC_MCM1` are not visible.

Study notes: read this file as a data dictionary, not as algorithmic code. Group symbols by hardware block prefix first, then by repeated instance number. When tracing driver behavior, pair these mask/shift definitions with the corresponding register address header and the call sites that use AMD register helper macros.
