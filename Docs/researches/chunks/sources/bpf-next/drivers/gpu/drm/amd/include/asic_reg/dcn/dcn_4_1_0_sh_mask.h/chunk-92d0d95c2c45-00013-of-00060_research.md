## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

Partial view of an AMD DCN 4.1.0 ASIC register shift/mask header. This chunk contains preprocessor constants for register field bit positions (`__SHIFT`) and masks (`_MASK`) used by AMDGPU display code to read, write, and compose MMIO register values.

Important visible register groups:

- `OTG3_*`: timing generator fields for dynamic refresh rate, request control, pipe update status, p-state keepout, and spare registers.
- `GSL_SOURCE_SELECT`, `OPTC_*`, `ODM_MEM_*`: OPTC/misc display block controls, clock gating, memory power force/disable/status fields.
- `DP0_*` and `DP1_*`: DisplayPort link, stream, PHY, timing, secondary packet, MST/MSE, ALPM, symbol counting, panel replay, and metadata packet fields. `DP1_*` largely mirrors `DP0_*` naming and bit layouts in the visible region.
- `DIG0_*`: digital front-end/back-end, HDMI, TMDS, AFMT, HDCP, FIFO, CRC, generic packet, metadata, and clock/reset controls.

Dependencies are implicit C preprocessor use only. The file does not define functions, types, or runtime logic in this chunk. Consumers likely combine these constants with register addresses from related AMD ASIC register headers and with field-update macros elsewhere in the driver.

Integration role: this header is ABI/binary-tooling-relevant because each mask/shift encodes hardware register layout. Display driver code depends on exact bit definitions when programming DCN display pipelines, DisplayPort/HDMI packet transmission, HDCP authentication state, PHY training, clock gating, memory power control, and double-buffered register updates.

Risks:

- The chunk starts mid-definition (`FT 0x10`), so preceding context is unavailable.
- A typo-like register name appears as `OTG3_OTG_DRR_CONTOL2` rather than `CONTROL2`; consumers must match the generated symbol exactly.
- Several masks use repeated `_MASK_MASK` naming, such as interrupt mask fields; this is expected from field names ending in `MASK`, but easy to misread.
- `DP0`/`DP1` blocks are highly repetitive; copy or generator errors could silently affect only one link instance.
- All constants assume 32-bit register fields. Incorrect signedness or truncation in consumers would be dangerous, especially with high-bit masks such as `0x80000000L`.

Study notes: read this as generated hardware description, not hand-authored control logic. Useful patterns are `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; field width is derivable from mask. Related implementation should be checked for helper macros that apply these pairs, especially around DP link training, HDMI packet programming, HDCP status handling, and double-buffer update sequencing.
