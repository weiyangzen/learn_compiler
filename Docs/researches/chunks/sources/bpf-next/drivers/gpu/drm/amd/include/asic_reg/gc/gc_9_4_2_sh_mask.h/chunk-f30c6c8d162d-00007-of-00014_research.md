## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`

Partial generated-style AMD GPU register bitfield header for GC 9.4.2. This chunk defines `#define` constants for register field shifts and masks, using the repeated naming convention:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Purpose: provide compile-time constants for encoding, decoding, and updating memory-mapped GPU registers in the AMD DRM driver. The visible section covers graphics front-end, primitive assembly, scan converter, UTCL1/MMU-related controls/status, and extensive performance counter select/data registers.

Important symbol groups:

- `WD_*`, `IA_*`, `VGT_*`: work distributor, input assembler, and geometry/vertex pipeline control/status fields. Examples include `WD_CNTL_STATUS`, `WD_UTCL1_CNTL`, `IA_UTCL1_STATUS`, `VGT_SYS_CONFIG`, `VGT_DMA_CONTROL`.
- `PA_*`: primitive assembler / scan converter fields, including `PA_CL_ENHANCE`, `PA_SC_ENHANCE`, `PA_SC_ENHANCE_1`, `PA_SC_BINNER_*`, FIFO sizing, tile steering, and UTCL1 control fields.
- `*_PERFCOUNTER*_LO/HI`: low/high data register masks for many blocks: `CPG`, `CPC`, `CPF`, `GRBM`, `WD`, `IA`, `VGT`, `PA_SU`, `PA_SC`, `SPI`, `SQ`, `SX`, `GDS`, `TA`, `TD`, `TCP`, `TCC`, `TCA`, `CB`, `DB`, `RLC`, `RMI`.
- `*_PERFCOUNTER*_SELECT`: performance monitor selector/configuration fields, typically including `PERF_SEL`, secondary selector fields, `CNTR_MODE`, `PERF_MODE`, and sometimes `SPM_MODE`.
- `CP_PERFMON_CNTL`: central command processor performance monitor state/control fields.
- `SQ_PERFCOUNTER_CTRL`, `SQ_PERFCOUNTER_MASK`, `SQ_PERFCOUNTER_CTRL2`: shader-stage enable masks, VMID filtering, shader mask selection, and force-enable behavior.

Dependencies are implicit C preprocessor use only; no functions, structs, includes, or runtime code appear in this chunk. These macros are intended to be consumed by register access helpers elsewhere, likely alongside companion address/register-offset headers.

Integration role: this file acts as ABI-adjacent hardware documentation encoded as C macros. Driver code can compose register values with masks/shifts while avoiding handwritten numeric bit positions. Performance tooling paths depend heavily on the `*_PERFCOUNTER*` definitions to program counters consistently across GPU blocks.

Risks:

- Numeric constants are hardware-contract values; any typo silently misprograms registers.
- Many fields are similarly named across blocks but have different selector widths, for example `PERF_SEL_MASK` may be `0xFF`, `0x1FF`, or `0x3FF`.
- Some registers expose reserved/spare/ECO fields; driver code should avoid altering them unless explicitly required by documented sequences.
- Several fields use full-width masks such as `0xFFFFFFFFL`; callers must preserve expected integer width and avoid signedness surprises.
- This is a partial chunk, so include guards, generated-source metadata, companion addresses, and actual use sites are not visible.

Study notes:

- Read masks and shifts as paired definitions; field value extraction is generally `(reg & MASK) >> SHIFT`.
- Performance counter registers come in data registers (`*_LO`, `*_HI`) and selector/control registers (`*_SELECT`, `*_SELECT1`, control/filter registers).
- `addressBlock` comments split the visible content into hardware register regions such as `gc_perfddec` for counter data and `gc_perfsdec` for counter selection/control.
- Repeated macro patterns are intentional; when comparing blocks, verify mask width and shift positions rather than assuming uniform layout.
