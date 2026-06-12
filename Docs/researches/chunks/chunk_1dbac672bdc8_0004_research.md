# Chunk Research: chunk_1dbac672bdc8_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 6590-8808

## Scope

This chunk is a middle slice of the generated DCN 3.5.1 shift/mask header. It contains only preprocessor constants for register bitfields, with names shaped as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

The range starts in the tail of `OTG1_PHYPLL_PIXEL_RATE_CNTL`, covers DCCG clock/audio/VSYNC controls, Azalia/HDA codec fields, DC perf monitor fields, DMU/SMU/ZSC timer and power-management controls, and a large part of the display interrupt status chain. It ends mid-register at `DISP_INTERRUPT_STATUS_CONTINUE19`, after the first four audio-enabled interrupt masks.

## APIs And Data Defined

- Defines 2,219 macros: 1,117 `__SHIFT` constants and 1,102 `_MASK` constants.
- The macros are the field-level API paired with register-offset macros from `dcn_3_5_1_offset.h`; consumers use these constants to pack, extract, or update fields inside 32-bit MMIO registers.
- Values are literal bit positions and masks, almost always hexadecimal with an `L` suffix for masks.
- Several fields occupy the whole register, using shift `0x0` and mask `0xFFFFFFFFL`, such as DTO phase/modulo values, GPU timer reads, audio descriptor data, LPIB snapshots, and perf counter low values.

Major register groups visible in this chunk:

- Pixel clock and DTO programming: `OTG2_PIXEL_RATE_CNTL`, `OTG3_PIXEL_RATE_CNTL`, `DP_DTO2/3_PHASE`, `DP_DTO2/3_MODULO`, `OTG*_PHYPLL_PIXEL_RATE_CNTL`, `DPPCLK*_DTO_PARAM`, `DPPCLK_DTO_CTRL`, `DTBCLK_DTO*_PHASE`, `DTBCLK_DTO*_MODULO`, `DTBCLK_DTO_DBUF_EN`, `HDMICHARCLK0_CLOCK_CNTL`, `HDMISTREAMCLK_CNTL`, and `HDMISTREAMCLK0_DTO_PARAM`.
- DCCG clock/reset/status controls: `DPPCLK_CGTT_BLK_CTRL_REG`, `DCCG_CAC_STATUS2`, `SYMCLK[A-E]_CLOCK_ENABLE`, `DCCG_SOFT_RESET`, `DSCCLK_DTO_CTRL`, `FORCE_SYMCLK_DISABLE`, `DCCG_GATE_DISABLE_CNTL3`, and `DENTIST_DISPCLK_CNTL`.
- DCCG audio and VSYNC support: `DCCG_AUDIO_DTO_SOURCE`, `DCCG_AUDIO_DTO0/1_PHASE`, `DCCG_AUDIO_DTO0/1_MODULE`, `DCCG_AUDIO_DTBCLK_DTO_PHASE`, `DCCG_AUDIO_DTBCLK_DTO_MODULO`, `DCCG_VSYNC_OTG0-5_LATCH_VALUE`, `DCCG_VSYNC_CNT_CTRL`, and `DCCG_VSYNC_CNT_INT_CTRL`.
- Azalia/HDA codec fields: root/function parameters, power state, subsystem ID response bytes, converter format/channel/digital-converter controls, GTC embedding, pin control, speaker/channel allocation, audio descriptors, multichannel controls, channel-status overrides, sink info, LPIB snapshots, format-changed state, remote keepalive, pin capabilities, and matching input converter/input pin variants.
- DC performance monitor fields for `DC_PERFMON0`, `DC_PERFMON1`, and `DC_PERFMON2`, including counter control, counter control 2, state, perfmon control, interrupt/status/ack fields, low/high values, and read selectors.
- DMU/SMU/power-management fields: `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, `SMU_INTERRUPT_CONTROL`, `ZSC_CNTL`, `ZSC_CNTL2`, `DMU_MISC_ALLOW_DS_FORCE`, `ZSC_STATUS`, and `DCPG_INTERRUPT_CONTROL_1`.
- GPU timer fields: `DC_GPU_TIMER_START_POSITION_V_UPDATE`, `DC_GPU_TIMER_START_POSITION_VSTARTUP`, `DC_GPU_TIMER_READ`, and `DC_GPU_TIMER_READ_CNTL`.
- Display interrupt status chain: `DISP_INTERRUPT_STATUS`, `DISP_INTERRUPT_STATUS_CONTINUE`, and `DISP_INTERRUPT_STATUS_CONTINUE2` through the visible part of `DISP_INTERRUPT_STATUS_CONTINUE19`.

## Control Flow

There is no executable control flow in this chunk. Its practical flow is compile-time macro expansion:

1. DCN 3.5.1 source includes this header and `dcn_3_5_1_offset.h`.
2. Register table or field helper macros paste symbolic register and field names into `mm<REGISTER>`, `<REGISTER>__<FIELD>__SHIFT`, and `<REGISTER>__<FIELD>_MASK`.
3. Access helpers read a 32-bit register value, clear the field mask, shift a new value into position, and write the result back; status paths use masks and shifts to test interrupt/status bits.

The interrupt status registers form a visible chained flow: each `DISP_INTERRUPT_STATUS*` register includes a high-bit `DISP_INTERRUPT_STATUS_CONTINUE*` field at bit 31. Consumers must follow that continuation bit to inspect the next status register.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to affect hardware state for clock source selection, DTO rates, soft resets, audio codec configuration, VSYNC capture/interrupt behavior, DC perf monitoring, DMU/SMU control, GPU timer snapshots, and display interrupt handling.
- The masks encode field widths. Incorrect widths can truncate programmed values or leak adjacent bits when updating packed registers.
- Interrupt masks map hardware events to bits, including OTG/OPTC underflow, HPD/AUX, DIG DP training and stream-disable events, HUBP perf/IHC events, flip and flip-away events, DCPG domain power-down events, DCIO DPCS errors, and Azalia endpoint audio events.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c` includes this header for DCN 3.5.1 DMUB support.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c` includes this header for IRQ source definitions and status handling.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c` includes this header for DCN 3.5.1 resource/register table setup.
- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`; this chunk does not define register addresses.
- Register access depends on AMD display MMIO helpers and generated register-list macros outside this chunk. This header only supplies field positions and masks.
- The semantics of many field values, such as selector enumerations, valid DTO ratios, power-state encodings, and interrupt acknowledge behavior, are not defined here; they come from hardware specs and consuming driver code.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A single wrong shift or mask can silently write the wrong hardware bit while still compiling.
- Shift/mask pairs must remain consistent. For a field with shift `N`, the mask must occupy the intended bits beginning at `N`; many consumers assume this when using generic field-update helpers.
- Macro spelling is part of the API. Token-pasting register macros depend on exact register and field names, including instance numbers such as `OTG2`, `DPPCLK3`, `AZALIA_F2`, `DC_PERFMON2`, and `DISP_INTERRUPT_STATUS_CONTINUE17`.
- Some apparently duplicated field names are intentional aliases, for example `STREAM_TYPE` and `STREAM_TYPE_R` sharing the same bit in Azalia converter format.
- Full-register masks such as `0xFFFFFFFFL` must not be narrowed by cleanup tools or integer-type rewrites.
- Interrupt continuation bits at `0x80000000L` are structural. Dropping or renaming them can make IRQ handling stop scanning later status registers.
- This is generated register-map data. Manual edits carry high risk unless they are derived from the same ASIC register database as the rest of the header.
- Chunk-local validation can report false mismatches because the requested range starts and ends inside register families.

## Unresolved Cross-Chunk References

- Lines before 6590 contain the start of `OTG1_PHYPLL_PIXEL_RATE_CNTL` and earlier OTG/DCCG definitions; this chunk only includes the last four `OTG1_PHYPLL_PIXEL_RATE_CNTL` macros.
- Lines after 8808 contain the rest of `DISP_INTERRUPT_STATUS_CONTINUE19`, including remaining audio-enabled masks, audio-disabled masks, DIGG masks, and the continuation to `DISP_INTERRUPT_STATUS_CONTINUE20`.
- The offset definitions for every register named here are outside this chunk in `dcn_3_5_1_offset.h`.
- Consumer code deciding which fields are read-only, write-one-to-clear, latched, or safe to update is outside this chunk.
- The hardware source database that generated these bit positions and masks is not visible here, so field meaning and reserved-bit policy cannot be independently confirmed from this slice.
