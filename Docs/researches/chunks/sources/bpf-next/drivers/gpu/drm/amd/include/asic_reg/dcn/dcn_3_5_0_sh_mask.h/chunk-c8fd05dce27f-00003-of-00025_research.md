## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`

This chunk is a hardware register bitfield header for AMD DCN 3.5.0 display/audio blocks. It defines C preprocessor constants for register field shifts and masks, almost entirely in the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. No functions, structs, enums, includes, or control flow are visible.

Important symbol groups:

- `AZF0INPUTENDPOINT1` through `AZF0INPUTENDPOINT7`: repeated Azalia/HDA input endpoint field definitions for codec input converters and input pins.
  - Converter fields cover audio widget capabilities, converter format, channel/stream ID, digital converter status/control, stream formats, and supported sample sizes/rates.
  - Pin fields cover widget capabilities, pin capabilities, unsolicited responses, pin sense, widget input enable, multichannel enable/mute/channel IDs, HBR capability/enable, channel allocation, hot plug audio enable, configuration defaults, LPIB snapshots, input activity, and infoframe fields.
- `AUDIO_DESCRIPTOR0` through `AUDIO_DESCRIPTOR13`: repeated audio descriptor byte layout fields:
  - `MAX_CHANNELS`
  - `SUPPORTED_FREQUENCIES`
  - `DESCRIPTOR_BYTE_2`
  - `SUPPORTED_FREQUENCIES_STEREO`
- `AZENDPOINT0` / `AZINPUTENDPOINT0`: immediate command input/output interface data and index masks, with 32-bit data masks and 17-bit index masks.
- DCCG/clocking groups:
  - `PHYPLL[A-E]_PIXCLK_RESYNC_CNTL`
  - `DP_DTO_DBUF_EN`
  - `DSCCLK[0-3]_DTO_PARAM`
  - `DPREFCLK_*`, `REFCLK_*`, `DISPCLK_*`, `SOCCLK_*`
  - `DCCG_GATE_DISABLE_CNTL*`
  - `DCCG_PERFMON_CNTL*`
  - `DCCG_DS_*`, `DCCG_GTC_*`
  - `SYMCLK32_*`, `DTBCLK_P_CNTL`
  - `OTG_PIXEL_RATE_DIV`, `OTG0_PIXEL_RATE_CNTL`, `OTG1_PIXEL_RATE_CNTL`
  - `DP_DTO0_PHASE`, `DP_DTO0_MODULO`

Dependencies and integration role: this file is meant to be included by AMDGPU DCN display driver code that programs MMIO registers using these masks and shifts. The macros encode the hardware ABI for DCN 3.5.0 registers; driver helpers can compose register values with `MASK`/`SHIFT` pairs without hard-coding bit positions at call sites.

Risks:

- The file is highly repetitive across endpoints, so generator or copy/paste errors would silently misprogram hardware.
- The chunk starts and ends mid-file; include guards, address definitions, and surrounding macro context are not visible.
- Masks use `L` suffixes; consumers must use suitably wide unsigned types when shifting or combining fields, especially masks such as `0x80000000L` and `0xFFFFFFFFL`.
- Endpoint definitions are structurally similar but endpoint numbers are embedded in names; wrong endpoint selection would compile cleanly but target the wrong hardware path.
- Clock-gating and DTO fields are timing-sensitive; incorrect masks/shifts can affect display clocking, audio routing, hotplug behavior, or link timing.

Study notes: read this as generated register metadata, not business logic. The naming convention is the main map: prefix identifies the hardware block/register instance, middle identifies the register, suffix identifies the field and whether it is a shift or mask. For behavior, pair this header with the code that writes these registers; this chunk alone only defines bit layouts, not when or why fields are programmed.
