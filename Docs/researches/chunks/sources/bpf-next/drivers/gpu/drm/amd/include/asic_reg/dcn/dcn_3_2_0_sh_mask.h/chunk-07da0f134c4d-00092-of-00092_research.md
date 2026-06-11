## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated AMD DCN 3.2 register field mask/shift header. It defines C preprocessor constants for bitfield extraction and composition, mostly for C20 PHY receiver adaptation, signal detect, TX equalization, PIPE/LPC PHY lane controls, vendor-defined register access, recalibration, and deskew controls.

Important symbols are all `#define`s following the pattern:

- `REGISTER__FIELD__SHIFT`: bit offset of a hardware field.
- `REGISTER__FIELD_MASK`: bit mask for the same field.
- Register groups include `C20_PHY_CR4_RAWLANEAONX_DIG_RX_*` for RX adaptation/DFE/CDR/signal-detect controls.
- `C20_PHY_LANE0_PIPE4_UPCSLANE_PIPE_LPC_PHY_*` and `C20_PHY_LANE1_PIPE4_UPCSLANE_PIPE_LPC_PHY_*` duplicate PIPE4/LPC PHY definitions per lane.
- VDR access fields such as `*_C20_VDR_WR_ADDRESS_L/H`, `*_WR_DATA_L/H`, `*_RD_ADDRESS_L/H`, and `*_RD_DATA_L/H` expose low/high byte accessors for vendor-defined register reads/writes.
- Link-mode/rate-related fields include `*_C20_VDR_CUSTOM_SERDES_RATE`, `*_C20_VDR_HDMI_RATE`, `*_VDR_CUSTOM_WIDTH`, `*_IS_DP`, and `*_IS_FRL`.
- Calibration control appears in `*_C20_VDR_RECAL_BANK_SEL`, `*_RECAL_FORCE_EN`, `*_RECAL_SKIP_EN`, `*_DESKEW_EN`, and `*_RECAL_OVRD`.

There are no functions, structs, enums, includes, or executable logic in this visible chunk. Its dependency direction is outward: C driver code can include this header and combine these constants with register addresses from companion AMD ASIC register headers. The visible `#endif` indicates this is the end of a guarded header, but the guard name is outside the chunk.

Integration role is low-level hardware ABI support. These constants encode the bit layout expected by DCN 3.2 AMD GPU display/PHY programming paths. Correctness depends on the values matching the silicon/register specification exactly; driver register read-modify-write helpers likely use these masks and shifts to avoid hard-coded bit positions.

Risks are mostly generated-header risks: a wrong mask or shift silently corrupts hardware programming, especially for PHY training, RX adaptation, CDR, margining, recalibration, or lane-specific TX equalization. The lane0/lane1 sections are highly repetitive, so copy/generation drift is possible. Reserved-bit masks are present and should be respected by callers; writing reserved fields can cause undefined hardware behavior. Many fields are only 8 or 16 bits wide despite using C integer literals with `L` suffix, so callers must still preserve register width and avoid assuming full 32-bit fields.

Study notes: read this file as a hardware map, not as algorithmic code. The key pattern is `value = (reg & FIELD_MASK) >> FIELD_SHIFT`, and writes should normally preserve unrelated bits with mask-based updates. Compare lane0 and lane1 definitions when debugging per-lane behavior, and cross-reference companion address headers to find the actual register offsets for these field definitions.
