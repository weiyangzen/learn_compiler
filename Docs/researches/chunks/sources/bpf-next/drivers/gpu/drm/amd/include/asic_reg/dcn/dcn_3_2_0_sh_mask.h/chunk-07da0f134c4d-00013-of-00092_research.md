## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style hardware register bitfield header for AMD DCN 3.2 display blocks. It defines `#define` constants for register field shifts and masks, using the naming pattern `<INSTANCE>_<REGISTER>__<FIELD>__SHIFT` and `<...>_MASK`. The values are raw bit positions and 32-bit masks used by driver code to compose, update, and decode MMIO register values.

Important visible groups:

- `DP1_*`, `DP2_*`, and partial `DP3_*` DisplayPort definitions cover link state, pixel format, MSA timing/colorimetry, stream enable/status, DPHY controls, CRC, fast training, secondary data packet control, MST/MSE slot allocation, DSC, metadata transmission, ALPM/AUX-less ALPM, and GSP packet controls.
- `DIG1_*` and `DIG2_*` digital front/back-end definitions cover source routing, CRC/test pattern generation, FIFO controls, HDMI metadata/control/status, audio clocking, ACR/N/CTS fields, HDMI generic packet scheduling, double-buffer control, TMDS control patterns, and forced DIG disable.
- Repeated packet-control blocks expose many per-packet fields: `SEND`, `CONT`, `LINE_REFERENCE`, `UPDATE_LOCK_DISABLE`, immediate-send, pending, and line-number fields for HDMI generic packets `0..14` and DP GSP packets.
- Double-buffer/status fields appear in `*_DB_CONTROL`, `*_GSP_EN_DB_STATUS`, and `*_GENERIC_PACKET_CONTROL10`, which likely coordinate atomic-ish register updates with vertical update timing.

Dependencies are purely preprocessor-level: this header provides constants but no functions, types, or includes in the visible chunk. It is intended to be consumed by AMDGPU/DC display code, usually through register access helpers/macros that pair masks and shifts to set or read fields.

Integration role: this file is ABI/binary-tooling-relevant because the constants encode the hardware programming interface for DCN 3.2 display engines. A wrong mask or shift would silently program the wrong hardware bits, affecting link training, HDMI/DP packet emission, audio timing, ALPM power behavior, CRC diagnostics, or display stream enablement.

Risks and gotchas:

- The chunk begins mid-definition and ends mid-`DP3_DP_LINK_FRAMING_CNTL`, so this is only a partial view.
- Many blocks are near-identical across instances (`DIG1`/`DIG2`, `DP2`/`DP3`), making copy/paste or generator drift hard to detect by inspection.
- Several fields use high bits such as `0x80000000L`; consumers must treat values as unsigned-width register masks where signed promotion could matter.
- Fields with side-effect semantics in their names, such as `*_ACK`, `*_CLEAR`, `*_RESET`, `*_SEND`, and `*_IMMEDIATE`, should not be manipulated casually through broad read-modify-write paths without understanding hardware behavior.
- Status/pending fields and enable fields share registers in some cases, so driver code must preserve unrelated bits carefully.

Study notes: read this header as a register map, not application logic. The useful learning pattern is how GPU drivers abstract hardware bitfields: masks define the occupied bits, shifts define value placement, and higher-level display code uses these constants to program protocol-specific behavior for DP, HDMI, TMDS, audio packets, secondary data packets, training patterns, CRC, and power-management sequences.
