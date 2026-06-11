## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`

This chunk is a generated-style AMD DCN 3.2.0 register field header. It defines `#define` constants for bit shifts and masks used to access hardware register fields, primarily for Azalia/HD-audio codec endpoint state and C20 PHY CR0 supervisor digital controls. There is no executable logic here; its role is ABI-like register layout definition for driver code that reads or writes MMIO/register-indirect fields.

Important visible symbol families:

- `AZF0ENDPOINT7_AZALIA_F0_*`: output endpoint 7 audio pin/control fields, including IEC 60958 channel-status override fields, association info, output active status, LPIB snapshot/timer fields, coding type, format-change status, wireless display identification, remote keepalive, and audio enabled/disabled/format-change interrupt status.
- `AZF0INPUTENDPOINT{0..7}_AZALIA_F0_*`: repeated input endpoint register field definitions. Each endpoint has converter capabilities, converter format, channel/stream ID, digital converter controls, supported stream formats/rates, pin widget capabilities, pin capabilities, unsolicited response controls, input-pin sense, widget enable, multichannel enable maps, HBR response, channel allocation, hot-plug/audio enable state, configuration default, LPIB fields, input status, and infoframe fields.
- `C20_PHY_CR0_SUP_DIG_*`: C20 PHY CR0 digital supervisor field definitions for IDCODE, reference clock overrides, MPLLA/MPLLB divider overrides, HDMI overrides, and the start of MPLLA override fields.

The structure is regular: each hardware register comment is followed by `FIELD__SHIFT` and `FIELD_MASK` constants. Masks are mostly 32-bit audio endpoint masks with `L` suffixes, while C20 PHY fields are 16-bit masks. The input endpoint blocks are near-identical across endpoints 0 through 7, differing only in the endpoint number embedded in the macro name.

Dependencies are implicit rather than included in this chunk. These macros are meant to be consumed by AMDGPU/DCN register helper code that combines a register address definition with `*_MASK` and `*_SHIFT` constants to pack/unpack fields. The file itself depends on C preprocessor inclusion and exact macro naming conventions matching the rest of the ASIC register headers.

Integration role: this header is part of the hardware definition layer. Higher-level display/audio code should not hard-code bit positions for Azalia endpoint or PHY programming; it should use these constants so register access stays tied to the generated ASIC database.

Risks and cautions:

- The chunk starts and ends mid-file; the first visible line appears truncated, and the final `MPLLA_CTL_BUF_BYPASS_MASK` definition is incomplete in the prompt.
- Because this is register ABI data, typo-level changes can silently corrupt hardware programming.
- Repeated endpoint blocks increase copy/paste risk; endpoint number mismatches in macro names would be hard to detect by type checking.
- Reserved fields such as `RESERVED_15_14` and `RESERVED_15_10` are defined but should generally be preserved unless hardware documentation says otherwise.

Study notes: treat this as a machine-generated register map. The main thing to learn is the naming convention: `REGISTER__FIELD__SHIFT` gives the right shift amount, and `REGISTER__FIELD_MASK` gives the unshifted field mask in register position. Audio endpoint fields map closely to HD-audio concepts such as stream format, channel allocation, unsolicited responses, HBR, pin sense, and LPIB snapshots; the C20 PHY fields map to clock/reference/PLL override controls.
