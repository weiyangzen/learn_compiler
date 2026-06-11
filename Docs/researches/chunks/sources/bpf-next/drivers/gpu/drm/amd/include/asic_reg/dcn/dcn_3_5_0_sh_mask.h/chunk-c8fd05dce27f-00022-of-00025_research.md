## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is a partial view of an AMD DCN 3.5.0 ASIC register shift/mask header. It contains only preprocessor constants: register-field `__SHIFT` values and corresponding bit `MASK` values used by driver code to pack, unpack, set, clear, and test hardware register fields. There are no functions, structs, control flow, or direct hardware accesses in this visible slice.

Important symbol groups visible here include:

- `AZCONTROLLER*`, `AZENDPOINT*`, `AZINPUTENDPOINT*`, `GLOBAL_CAPABILITIES`, `GLOBAL_CONTROL`, `INTERRUPT_CONTROL`, `INTERRUPT_STATUS`: Azalia/HDA-style audio controller fields for CORB/RIRB DMA rings, immediate commands, payload capability, controller reset/flush, stream interrupts, wall clock, and DMA position buffers.
- `DCCG_*`, `SYMCLK*`, `PHY*SYMCLK*`, `DSCCLK_DTO_CTRL`, `DPPCLK_CTRL`: display clock generation and gate-disable controls for symbol clocks, PHY symbol clocks, DSC clocks, DPP clocks, and HDMI stream clock.
- `DMU_*`, `DMCUB_*`, `ZSC_CNTL`, `DOMAIN22..25_*`, `DCPG_INTERRUPT_*`: display microcontroller, security level, scratch registers, clock/power gating, power-domain status, and power up/down interrupt control/status fields.
- `DCHUBBUB_*`, `MCIF_WB_*`, `MMHUBBUB_*`: display hub memory arbitration, QoS, p-state/c-state handling, watermark programming, MALL state, SDPIF security/noalloc controls, and writeback/p-state watermark fields.
- `HUBP0..3_*`, `HUBPREQ0..3_*`, `HUBPRET0..3_*`: per-pipe hubp request/status controls, MALL configuration/status, VM page configuration, debug fields, forced UCLK p-state controls, vblank/read-line status, and self-refresh/p-state permission status.
- `DPP_TOP0..3_DPP_CONTROL`: per-DPP fine-grain clock-gating reporting disable field.
- `MPCC*` and `MPCC_MCM*`: compositor color-management fields, including movable CM location, shaper LUT configuration, shaper RAM A/B region programming, 3D LUT controls/data, 1D LUT controls/data, LUT write/read selectors, offsets/scales, and memory power controls.

Dependencies are purely textual C preprocessor usage. Consumers elsewhere in the AMD DRM DC code likely combine these constants with register address headers and helper macros, but this chunk itself shows no includes or helper definitions. The naming convention encodes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, allowing generic register macros to reference field names mechanically.

Integration role: this file is ABI/binary-tooling-relevant because these constants define the exact hardware bit layout expected by the compiled kernel driver. Any mismatch between shift and mask values can cause incorrect MMIO register programming, which may affect display clocks, power gating, interrupts, memory security levels, color pipelines, audio DMA, or display hub arbitration.

Risks and caveats:

- The chunk begins mid-definition (`US_CLEAR__SHIFT 0x1f`) and ends mid-symbol (`...__SHI`), so file boundaries and surrounding macro context are unavailable.
- Many masks use high bits such as `0x80000000L`; use with signed types can be error-prone if downstream code does not use unsigned register-width types.
- Repeated per-instance definitions (`HUBP0..3`, `MPCC_MCM0..1`) are mechanically similar; copy-generation mistakes are hard to notice manually.
- Field names ending in `_MASK_MASK`, such as `DCPG_INTERRUPT_CONTROL_3__DOMAIN22_POWER_UP_INT_MASK_MASK`, appear intentional because the field itself is named `..._MASK`, but they are visually easy to confuse.
- These constants should be treated as generated hardware contract data, not as ordinary hand-maintained logic.

Study notes: read this header as a register map, grouping by hardware block prefix. For each field, the usable value is shifted by `__SHIFT` and constrained by `MASK`. The most important conceptual blocks in this slice are audio controller command/DMA rings, display clock/power gating, DMCUB/DMU control, display hub memory and p-state arbitration, per-pipe HUBP request/MALL status, and MPCC color-management LUT programming.
