## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

This chunk is a partial view of a large AMD DCN 3.1.2 ASIC register shift/mask header. It contains C preprocessor constants for Azalia/HD-audio codec endpoint register bitfields, mainly `AZF0ENDPOINT4` through `AZF0ENDPOINT7` output endpoints and `AZF0INPUTENDPOINT0`/`1` input endpoints. The file provides `_SHIFT` and `_MASK` definitions used by driver code to pack, extract, or update fields in memory-mapped hardware registers.

Important symbol patterns:
- Output endpoint blocks: `AZF0ENDPOINT{4,5,6,7}_AZALIA_F0_CODEC_*`.
- Input endpoint blocks: `AZF0INPUTENDPOINT{0,1}_AZALIA_F0_CODEC_INPUT_*`.
- Each register field is represented as:
  - `...__FIELD__SHIFT`
  - `...__FIELD_MASK`
- Visible register groups include converter capabilities, converter format, channel/stream IDs, digital converter controls, supported stream formats/rates, pin capabilities, unsolicited responses, pin sense, widget control, speaker/channel allocation, audio descriptors, multichannel enables, HBR, sink info, hot plug control, IEC 60958 channel-status overrides, LPIB snapshots, coding type, format-change status, wireless display identification, remote keepalive, and audio interrupt status.

The output endpoint sections are highly repetitive. Endpoints 5, 6, and 7 expose nearly identical layouts for converter controls and pin controls. Endpoint 4 is visible only from a later pin-control portion at the start of the chunk. The repeated layout suggests each display/audio endpoint has the same hardware register schema with endpoint-specific prefixes.

The input endpoint sections differ from output endpoints in naming and some fields:
- Input pin sense includes both `IMPEDANCE_SENSE` and `PRESENCE_DETECT`.
- Widget control uses `IN_ENABLE` instead of output `OUT_ENABLE`.
- Input multichannel enable fields enumerate channels `0` through `7` across two registers.
- Input-specific status/infoframe fields include `INPUT_STATUS_CONTROL` and `INFOFRAME`.

Dependencies are implicit C preprocessor consumers in AMD DRM display/audio code. This header itself has no functions, types, includes, or runtime logic in the visible chunk. Its integration role is ABI/binary-tooling relevant because register masks and shifts must match the GPU hardware specification exactly; downstream code likely combines these constants with register read/write helpers.

Risks:
- A single incorrect mask or shift silently corrupts hardware programming.
- The repeated endpoint blocks are error-prone if generated data is inconsistent across endpoints.
- Field names such as `AUDIO_ENABLED_MASK_MASK` are awkward but intentional: the first `MASK` appears to be part of the hardware field name, while the suffix denotes the bitmask macro.
- The chunk begins mid-definition and ends mid-definition, so file guards, includes, generation metadata, and full endpoint coverage are not visible here.

Study notes:
- Treat this as generated register metadata, not hand-authored driver logic.
- When tracing behavior, search for exact macro prefixes like `AZF0ENDPOINT5_AZALIA_F0_CODEC_PIN_CONTROL_HOT_PLUG_CONTROL` in implementation files.
- For field use, verify both `_SHIFT` and `_MASK` are applied together; masks are 32-bit-style constants with `L` suffix.
- Compare endpoint blocks mechanically if auditing hardware-schema drift; visible endpoint 5/6/7 output blocks appear structurally parallel.
