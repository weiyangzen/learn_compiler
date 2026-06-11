## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`

Partial view of an AMD GPU register bitfield mask header for GC 9.2.1. This chunk contains only preprocessor constants: `*_SHIFT` and `*_MASK` definitions for hardware registers, grouped by comments and address blocks. It is data/configuration source used by driver code to pack, unpack, and test fields in 32-bit MMIO or indirect-register values.

Important visible areas:

- `GC_CAC_*`: clock/activity counter or weighting fields for blocks such as `TCP`, `TD`, `VGT`, `WD`, `UTCL2_ROUTER`, `UTCL2_VML2`, and `UTCL2_WALKER`. These define override select/value fields, accumulator masks, and 16-bit signal weights.
- `PCC_*`: stall pattern and throttle reincrement/decrement pattern fields. Patterns are packed into 15-bit, 3-bit, or 5-bit fields depending on register.
- `addressBlock: secacind`: `SE_CAC_CNTL`, `SE_CAC_OVR_SEL`, and `SE_CAC_OVR_VAL`, including CAC force-disable, threshold, block ID, signal ID, and full-width override fields.
- `addressBlock: sqind`: shader queue debug and wave state fields, including `SQ_DEBUG_STS_*`, `SQ_WAVE_MODE`, `SQ_WAVE_STATUS`, trap status, hardware ID, GPR/LDS allocation, instruction buffer status, PC/instruction words, TTMP registers, `M0`, `EXEC`, and interrupt word encodings.
- `addressBlock: didtind`: DIDT and EDC control fields for `SQ`, `DB`, `TD`, and `TCP`, with repeated register layouts for control, tuning, stall control, auto-release, stall patterns, MPD scale factors, throttle controls, weights, EDC controls, EDC stall delays, event counters, min/max power, and thresholds.

Dependencies are implicit C preprocessor consumers. This file itself includes no functions, structs, includes, or executable logic in the visible chunk. Integration is by name convention: driver code can combine register values using symbols like `DIDT_SQ_CTRL0__DIDT_CTRL_EN_MASK` and `DIDT_SQ_CTRL0__DIDT_CTRL_EN__SHIFT` rather than hard-coded bit positions.

Risks and care points:

- Values are hardware ABI: changing masks or shifts can silently break register programming, debug decoding, power throttling, interrupts, or wave-state inspection.
- Many register families intentionally repeat layouts across blocks (`SQ`, `DB`, `TD`, `TCP`); copy/paste-looking duplication should not be refactored without validating generated-header conventions.
- Some fields occupy high bits, e.g. `0xC0000000L`, `0xE0000000L`, `0xFFFF0000L`; consumers should use unsigned-width-safe operations to avoid sign-extension issues.
- The visible chunk starts mid-definition (`VRD_TCP__OVRRD_SELECT__SHIFT` appears without its leading `#define` in the prompt), so this is a partial view and should not be treated as a complete header excerpt.

Study notes: read these macros as a register map, not hand-authored business logic. The naming pattern is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. To extract a field: mask the register value, then shift right by the matching shift. To set a field: shift left by the matching shift, mask it, and merge into the register value.
