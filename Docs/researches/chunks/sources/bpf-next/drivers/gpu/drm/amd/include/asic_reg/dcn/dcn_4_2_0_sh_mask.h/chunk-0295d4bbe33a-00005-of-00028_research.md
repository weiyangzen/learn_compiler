## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

This chunk is part of an AMD DCN 4.2.0 ASIC register shift/mask header. It defines C preprocessor constants for bitfield positions (`__SHIFT`) and bit masks (`__MASK`) used by DRM AMDGPU display/audio driver code to program memory-mapped hardware registers safely.

Visible content covers several register blocks:

- `AZSTREAM1_0` through `AZSTREAM7_0`: HDMI/DisplayPort audio stream descriptor fields, including stream reset/run, interrupt enables/status, FIFO/descriptor errors, stream number, cyclic buffer length, BDL pointer base addresses, audio format fields, and link position aliases.
- `dce_dc_dccg_dccg_dispdec`: display clock generator control fields for PHY pixel clock resync, DP DTO enable, stream clocks, symbol clocks, gate-disable controls, DTO phase/modulo registers, OTG pixel rates, time-base divisors, DISPCLK frequency changes, soft reset, audio DTO source/phase/module, vsync counters, and DCCG performance controls.
- `dce_dc_dccg_dccg_dfs_dispdec`: `DENTIST_DISPCLK_CNTL` divider/change-status fields for display and DPP clocks.
- `azroot_f2codecind`, `azendpoint_f2codecind`, `azinputendpoint_f2codecind`: Azalia/HDA codec root, converter, pin, input converter, and input pin fields. These include vendor/device IDs, power states, supported formats/rates, channel stream IDs, digital converter status, pin sense/configuration defaults, speaker/channel allocation, HBR, LPIB snapshots, InfoFrame/channel status, and codec CS override fields.
- `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec` and start of `dcperfmon1`: display performance monitor counter control, counter state, interrupt/status, high/low counter value, and selection fields.

Important symbol pattern:

- Register field macros are named as:
  `REGISTER__FIELD__SHIFT`
  `REGISTER__FIELD_MASK`
- Masks are 32-bit hex constants with `L` suffix, intended for read-modify-write operations and field extraction.
- Repeated register families use numbered prefixes, e.g. `AZSTREAMn_0`, `OTGn`, `DP_DTOn`, `DPPCLKn`, `DC_PERFMONn`.
- Some fields expose full-register masks such as `0xFFFFFFFFL`; others are single-bit enables/status bits or packed multi-bit selectors.

Dependencies are implicit: this header is consumed by AMD display driver C code and likely paired with address-definition headers for the same ASIC generation. It does not include functions or types in the visible chunk; integration depends on driver helper macros that combine register addresses with these shift/mask definitions.

Risks:

- This is hardware ABI-like data. Incorrect masks or shifts can misprogram display/audio hardware, break clocks, corrupt audio DMA state, or cause hangs.
- Many repeated blocks differ only by index; copy/paste or generator errors are hard to spot manually.
- Some fields are status/clear/enable bits in the same register family, so write semantics matter but are not documented in this header.
- The chunk starts and ends mid-file, so include guards, generation comments, and neighboring definitions are not visible.

Study notes:

- Treat this as generated register metadata, not hand-authored logic.
- When tracing usage, search for the register base name without `__SHIFT`/`_MASK`, e.g. `DCCG_AUDIO_DTO_SOURCE`, `OTG0_PIXEL_RATE_CNTL`, or `AZSTREAM1_0_OUTPUT_STREAM_DESCRIPTOR_FORMAT`.
- For behavior, pair these masks with the register address header and the driver code that performs `REG_SET`, `REG_UPDATE`, or equivalent AMD register macros.
- The audio-related `AZSTREAM*` and `AZALIA_F2_*` sections are relevant to display audio over HDMI/DP; the `DCCG_*`, `DTO`, and `OTG*` sections are relevant to display clock programming and diagnostics.
