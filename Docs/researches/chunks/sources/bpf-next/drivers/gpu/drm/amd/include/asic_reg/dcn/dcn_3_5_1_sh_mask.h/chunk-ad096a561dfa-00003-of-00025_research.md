## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`

This chunk is a generated-style AMD DCN 3.5.1 register field mask/shift header. It defines preprocessor constants for bit positions and masks used to program or decode display/audio hardware registers. The visible region is entirely `#define` data: no functions, structs, includes, or conditional compilation appear in this partial view.

Important symbol families:

- `AZF0INPUTENDPOINT{1..7}_...`: repeated Azalia/HDA codec input endpoint fields for input converters and input pins.
  - Converter format fields: `NUMBER_OF_CHANNELS`, `BITS_PER_SAMPLE`, `SAMPLE_BASE_DIVISOR`, `SAMPLE_BASE_MULTIPLE`, `SAMPLE_BASE_RATE`, `STREAM_TYPE`.
  - Digital converter fields: `DIGEN`, validity/config flags, copyright/professional/non-audio bits, channel status `CC`, `KEEPALIVE`.
  - Pin capabilities and controls: jack detection, HDMI/DP capability, unsolicited response tags, pin sense, multichannel enable/mute/channel IDs, HBR, channel allocation, hotplug audio enable, default configuration, LPIB snapshots, input status, and infoframe validity.
- `AUDIO_DESCRIPTOR{0..13}_...`: per-descriptor HDMI/DP audio capability fields such as `MAX_CHANNELS`, `SUPPORTED_FREQUENCIES`, descriptor byte 2, and stereo frequency support.
- `AZENDPOINT0_...` and `AZINPUTENDPOINT0_...`: immediate command output/input interface data and index masks.
- DCCG/clocking families:
  - `PHYPLL{A..E}_PIXCLK_RESYNC_CNTL`: pixel clock resync, deep color DTO status/control, pixel clock enable.
  - `DP_DTO_DBUF_EN`: enable bits for DP DTO buffer paths 0 through 7.
  - `DSCCLK{0..3}_DTO_PARAM`, `DP_DTO0_PHASE`, `DP_DTO0_MODULO`, `DP_DTO1_PHASE`: DTO phase/modulo fields.
  - `DCCG_GATE_DISABLE_CNTL*`: gate-disable fields for display clocks, ref clocks, HDMI character clocks, symbol clocks, DP stream clocks, DTB clocks, etc.
  - `DPSTREAMCLK_CNTL`, `SYMCLK32_SE_CNTL`, `SYMCLK32_LE_CNTL`, `DTBCLK_P_CNTL`: source-select and enable fields for clock outputs.
  - Timebase/divider and frequency-change controls: `MICROSECOND_TIME_BASE_DIV`, `MILLISECOND_TIME_BASE_DIV`, `DISPCLK_FREQ_CHANGE_CNTL`.
  - Performance monitor controls: `DCCG_PERFMON_CNTL`, `DCCG_PERFMON_CNTL2`.

Dependencies are implicit: consumers must pair these `__SHIFT`/`_MASK` constants with matching register address definitions from nearby ASIC register headers and with AMD DRM register access helpers/macros. The names encode the register and field path; correctness depends on exact agreement with the hardware register spec.

Integration role: this header is ABI/binary-tooling relevant because it defines the bit-level contract for MMIO register programming in the AMD display driver. Higher-level DCN code likely uses these constants to compose register writes, extract status bits, and configure audio endpoints, hotplug audio state, pixel clocks, DTOs, clock gating, and timing counters.

Risks:

- The chunk starts mid-definition and ends mid-file, so file guards, includes, and surrounding register families are not visible.
- The endpoint blocks are highly repetitive; copy-generation mistakes would be hard to spot manually but could silently program the wrong bit for one endpoint.
- Mask widths vary from single bits to full `0xFFFFFFFFL`; callers must shift values before masking and avoid overflow/truncation assumptions.
- Several fields are status/control mixed in the same register, for example enable/status bits in clock and audio controls; read-modify-write code must preserve unrelated status or reserved bits.
- Clock gate-disable and DTO fields can affect display timing stability; incorrect masks could cause blank display, audio loss, or clocking errors.

Study notes: treat this file as hardware metadata, not business logic. The useful reading pattern is to group by register prefix, verify each `__SHIFT` aligns with its `_MASK`, and then inspect call sites that use the corresponding register names. For audio behavior, focus on `AZF0INPUTENDPOINT*` and `AUDIO_DESCRIPTOR*`; for display clock behavior, focus on `DCCG_*`, `DPSTREAMCLK_*`, `PHYPLL*`, `DTO`, and `OTG*_PIXEL_RATE*` families.
