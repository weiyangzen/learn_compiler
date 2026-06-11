## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.5 register bitfield header. It defines `#define` constants for register field shifts and masks, not executable logic. The visible scope covers DisplayPort and DIG/HDMI encoder blocks for `DP1`, `DIG1`, `DP2`, and the beginning of `DIG2`.

Important symbol pattern:

- Each field has paired macros: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Masks use 32-bit hexadecimal constants with `L` suffix, e.g. `0xFFFF0000L`.
- Address block comments group register namespaces:
  - `dce_dc_dio_dig1_dispdec`
  - `dce_dc_dio_dp2_dispdec`
  - `dce_dc_dio_dig2_dispdec`
- The chunk begins mid-definition for `DP1_DP_SEC_CNTL1`, so prior context is missing.
- The chunk ends truncated inside `DIG2_HDMI_GENERIC_PACKET_CONTROL2`, so the visible `DIG2` block is incomplete.

Major visible register groups:

- `DP1_*` and `DP2_*`: DisplayPort link, stream, PHY, secondary-data packet, MST/MSE, DSC, ALPM, generic secondary packet, metadata, and double-buffer control fields.
- `DIG1_*` and `DIG2_*`: digital front-end/back-end, HDMI packet generation, TMDS, CRC, FIFO status, metadata, ACR audio clock regeneration, infoframes, generic packets, and DB control fields.
- `DP*_DP_MSE_SAT*` and matching `*_STATUS`: slot allocation table fields for MST-style stream mapping, encryption flags, and slot counts.
- `DP*_DP_SEC_CNTL*` / `DP*_DP_GSP*_CNTL`: generic secondary packet enable/send/status/line-number controls.
- `DIG*_HDMI_GENERIC_PACKET_CONTROL*`: send/continuous/line-reference/update-lock/immediate-send controls for generic HDMI packets `0..14`.

Dependencies and integration role:

- This header is intended to be included by AMD DRM/DC display code that performs register read/modify/write operations.
- It depends on consumers knowing register addresses elsewhere; this file only supplies bit positions and masks.
- Driver code likely combines these macros with register access helpers to pack field values safely into MMIO register values.
- The repeating `DP1`/`DP2` and `DIG1`/`DIG2` namespaces allow shared logic to target different display instances through instance-specific macro sets.

Risks and sharp edges:

- Because this is hardware ABI/MMIO surface, incorrect masks or shifts can silently program the wrong hardware bits.
- Many fields are status, ack, pending, or clear bits; consumers must distinguish read-only status from write-one-to-clear or command bits using hardware docs or surrounding code.
- Repeated blocks are highly regular but not necessarily semantically identical; copy/paste assumptions between `DP1`, `DP2`, `DIG1`, and `DIG2` should be checked against actual macros.
- Some mask names include duplicated words such as `HDMI_ERROR_MASK_MASK`, reflecting field name plus `_MASK`; consumers should not “clean up” names without updating all references.
- The chunk is partial, so header guards, includes, address definitions, earlier `DP1` fields, and later `DIG2` fields are not visible.

Study notes:

- Treat this file as generated register metadata rather than hand-authored driver behavior.
- The key skill is reading field width from mask and placement from shift, e.g. `0xFFFF0000L` with shift `0x10` is a 16-bit upper-half field.
- Compare paired instance blocks to understand AMD display pipeline replication: `DP1` and `DP2` expose nearly identical DP control surfaces; `DIG1` and `DIG2` expose nearly identical HDMI/TMDS/DIG surfaces.
- For debugging display bring-up, packet timing, HDMI metadata, DSC, MST, or ALPM behavior, these macros identify which bits driver code is manipulating.
