## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.4 register bitfield header. It defines `#define` constants for register field shifts and masks, used to pack/unpack MMIO register values for display pipeline blocks. The visible chunk is partial: it starts mid-definition and ends mid-macro, so surrounding include guards, register addresses, and helper usage are not visible.

Important symbol groups:

- `CM2_CM_SHAPER_*`, `CM2_CM_3DLUT_*`, `CM2_CM_MEM_PWR_*`: color-management shaper RAM, 3D LUT, and memory power bitfields for a `CM2` block.
- `DC_PERFMON12_*`: display performance monitor counter control/status fields, including event selection, run/interrupt controls, counter states, high/low counter reads, and interrupt ack/status bits.
- `DPP_TOP3_*`: DPP top-level control, soft reset, CRC controls/values, and host read rate control.
- `CNVC_CFG3_*`: converter configuration for surface pixel format, alpha handling, format expansion, color keying, pre-dealpha/pre-realpha, pre-CSC matrices, coefficient format, and pre-degamma.
- `CNVC_CUR3_*`: cursor enable/mode/color/floating-point scale-bias bitfields.
- `DSCL3_*`: scaler coefficient RAM access, scaler mode/taps/ratios/init values, overscan, recout/MPC sizes, line buffer memory, memory power, and output buffer controls.
- `CM3_*`: color-management block fields for post-CSC, gamut remap, gamma correction, blend gamma, shaper LUTs, RAMA/RAMB region descriptors, memory power, coefficient formats, dealpha, and HDR multiplier.

The dominant convention is `<REGISTER>__<FIELD>__SHIFT` paired with `<REGISTER>__<FIELD>_MASK`. Most paired region registers pack two logical regions into one 32-bit word: first region fields at shifts `0x0` and `0xc`, second region fields at `0x10` and `0x1c`, with masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.

Dependencies are implicit only: this header has no visible includes or functions, but these constants are meant for low-level AMD display driver register access code that composes register values with shifts/masks. The integration role is hardware ABI definition: these values must match the DCN 3.1.4 register layout exactly.

Risks:

- Any incorrect mask/shift silently programs the wrong hardware bits.
- The file is highly repetitive, so copy-generation errors are hard to spot by review.
- Several fields are status/ack/control bits in the same register family; writing masks without preserving unrelated bits could alter hardware state.
- This chunk is incomplete, so consumers, address definitions, include guards, and any generation provenance cannot be verified here.
- The `L` suffix makes constants C `long`; width/sign behavior depends on target ABI, though values shown are intended as 32-bit masks.

Study notes: treat this as data, not logic. When reading driver code using these macros, trace each register family by block prefix (`CNVC_CFG3`, `DSCL3`, `CM3`, etc.) and pair `_MASK` with `_SHIFT` for field extraction or insertion. For color-pipeline work, the key visible areas are pre-CSC, post-CSC, gamut remap, gamma/blend gamma LUTs, shaper LUTs, and 3D LUT programming.
