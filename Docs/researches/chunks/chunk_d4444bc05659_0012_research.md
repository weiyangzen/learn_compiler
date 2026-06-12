# Chunk Research: chunk_d4444bc05659_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 27738-30159

## Scope

This chunk is a generated DCN 3.2.0 register shift/mask header slice for display I/O blocks. It starts after the `HPD0_DC_HPD_INT_STATUS` definitions, covers the remainder of HPD0 plus HPD1-HPD4 hot-plug-detect fields, the full visible DP0 encoder/link block, the full visible DIG0 HDMI/TMDS block, and the beginning of the DP1 block through the first six `DP1_DP_ALPM_CNTL` shift definitions.

The content is data-only C preprocessor material. It defines no functions, structs, enums, inline helpers, or runtime statements. The visible API is 2,168 `#define` constants: 1,087 `__SHIFT` macros and 1,081 `_MASK` macros. The shift/mask count mismatch is caused by the chunk ending inside `DP1_DP_ALPM_CNTL`, where several shifts are visible but their masks continue after line 30159.

## APIs And Data Defined

- Public macro shape is `<REGISTER>__<FIELD>__SHIFT` for a field bit offset and `<REGISTER>__<FIELD>_MASK` for the corresponding 32-bit register mask.
- These macros are consumed together with the matching DCN 3.2.0 offset header. The offset header provides register addresses; this header provides field packing and extraction constants.
- `HPD0` through `HPD4` fields cover hot-plug interrupt status/control, HPD sense, RX interrupt status/ack/enable, connection and RX timers, HPD enable, fast-train connect delays, and connect/disconnect toggle-filter delays. HPD0 is partial in this chunk because its status register is immediately before the requested range.
- `DP0` fields cover DisplayPort link control, pixel format, MSA colorimetry/misc/timing/VBID fields, stream enable/blanking/control, steering FIFO, video timing and M/N values, link framing, DPHY training/symbol/scrambler/CRC/fast-training controls and status, secondary data packets, audio M/N, MST/MSE slot allocation tables, MSO controls, DSC enable, metadata transmission, ALPM and auxless-ALPM controls, GSP8-GSP11 controls, and GSP double-buffer status.
- `DIG0` fields cover front-end and back-end DIG control, output CRC, clock/test/random pattern generation, FIFO controls, HDMI metadata/audio/ACR/VBI/infoframe/generic-packet controls, HDMI status and GC fields, HDMI double-buffer controls, ACR values/status, AFMT, TMDS control characters/sync characters/control-bit generation/DC balancer controls, version, and forced disable.
- `DP1` repeats the DP0-style DisplayPort link/stream/DPHY/secondary-data/MSE/MSO/DSC/metadata register layout through `DP1_DP_ALPM_CNTL`. Within the requested range, `DP1_DP_ALPM_CNTL` only includes shifts for sleep/standby send and pending bits, immediate sleep/standby, and link-training switch between video.

## Control Flow

There is no direct control flow in this header chunk. Runtime behavior is affected indirectly when AMD display code uses these macros through register helper tables and MMIO accessors.

The typical consuming flow is:

1. A DCN 3.2.0 source file includes `dcn_3_2_0_offset.h` and `dcn_3_2_0_sh_mask.h`.
2. Register tables bind symbolic register names to offsets and bind field names to the generated `__SHIFT` and `_MASK` macros.
3. Read/modify/write helpers clear a field mask, shift the new field value into position, and write the composed register value through MMIO.
4. Polling or interrupt code reads MMIO registers and decodes status bits using the masks and shifts in this chunk.

The field names indicate the driver control paths that depend on this data: HPD interrupt handling, DP link bring-up and training, stream timing/programming, secondary-data and metadata packet scheduling, MST slot allocation, MSO/DSC setup, HDMI infoframe/generic-packet emission, HDMI audio clock regeneration, TMDS symbol/control generation, and ALPM sleep/standby transitions.

## State And Data Effects

- The chunk itself has no mutable state and performs no I/O.
- Constants in this chunk become compile-time data used to program and decode DCN 3.2.0 display hardware registers.
- Consumer writes can affect hot-plug interrupt enables and acknowledgements, HPD debounce/timing, DP link/PHY/training state, stream enablement, secondary packet scheduling, audio timestamping, MST/MSE slot allocation, MSO lane/pixel mapping, DSC enablement, HDMI packet generation, TMDS output behavior, and memory/power transition controls such as ALPM.
- Consumer reads use these masks to observe HPD sense/interrupt state, DPHY CRC and fast-training status, packet-send pending/active/deadline-missed state, double-buffer pending/taken state, MSE slot-allocation status, HDMI status, ACR readback/status, and DIG version/status-like fields.
- Fields named `*_ACK`, `*_CLR`, `*_PENDING`, `*_STATUS`, `*_SEND`, `*_SEND_ACTIVE`, and `*_DEADLINE_MISSED` imply hardware side effects or latched state in consumers. This header exposes bit locations only; read/write semantics must be supplied by hardware documentation or driver code.

## Dependencies

- Direct includes of `dcn_3_2_0_sh_mask.h` visible in this tree include:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_translate_dcn32.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn32/hw_factory_dcn32.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`
- The matching offset contract is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`.
- The constants depend on AMD display register-helper conventions that token-paste register and field names into `*_MASK` and `*__SHIFT` identifiers.
- Closely related code is under `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn32/`, `dc/gpio/dcn32/`, `dc/irq/dcn32/`, `dc/resource/dcn32/`, and `display/dmub/src/`, where these generated values are assembled into DCN 3.2 hardware tables and operations.

## Risks And Invariants

- Exact generated-map fidelity is the main invariant. A wrong bit shift or mask can silently program the wrong hardware field while compiling cleanly.
- Macro spelling is API. Consumers using token-pasted register tables require the register prefix, field separator, and suffix conventions to remain exact.
- Repeated instance blocks must remain instance-consistent. HPD1-HPD4 repeat the HPD layout, and DP1 largely repeats the DP0 layout. A copied `DP0` field inside a `DP1` block, or a single-instance mismatch, can misprogram only one physical link.
- The chunk starts in the middle of the HPD0 address block. Any analysis of HPD0 must include the preceding `HPD0_DC_HPD_INT_STATUS` definitions at lines 27725-27737.
- The chunk ends in the middle of `DP1_DP_ALPM_CNTL`. Local shift/mask pair checks will report extra shifts unless the following chunk is included.
- Some control/status fields are side-effect-sensitive by naming convention, especially ack/clear/send/taken fields. Treating these as ordinary read-write bits can clear interrupts, acknowledge events, or retrigger packet transmission.
- Large packet-control registers pack many repeated GSP or HDMI generic-packet fields into one register. Off-by-one slot mapping errors can schedule the wrong secondary data or HDMI generic packet.
- DP0 includes GSP8-GSP11 and auxless-ALPM registers in this range, while DP1 has not reached those corresponding later registers by line 30159. Cross-instance comparisons must account for the chunk boundary rather than assume a real hardware asymmetry.

## Unresolved Cross-Chunk References

- The `dcn_dc_dio_hpd0_dispdec` address block begins before this chunk, including `HPD0_DC_HPD_INT_STATUS`.
- `DP1_DP_ALPM_CNTL` continues after line 30159 with additional shifts and all visible masks for the ALPM fields.
- The rest of the DP1 block after ALPM, including DP1 GSP8-GSP11, GSP enable double-buffer status, and auxless-ALPM registers, is outside this range.
- Absolute register addresses are outside this chunk and must be resolved through `dcn_3_2_0_offset.h` and DCN 3.2 base-address tables.
- Legal field values, reset defaults, access type, and write-one-to-clear behavior are not encoded here; those semantics must come from hardware documentation or the consuming AMD display driver code.
- The generator or source database that produced this header is not visible in this chunk, so this slice cannot independently prove that the DCN 3.2.0 constants match the ASIC specification.
