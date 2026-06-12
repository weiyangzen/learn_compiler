# Chunk Research: chunk_16cab77e68e4_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`
Line range: 1-2614

## Scope

This chunk is the opening portion of the generated DCN 4.1.0 register offset header. It starts the MIT-licensed header guard `_dcn_4_1_0_OFFSET_HEADER` and then declares C preprocessor constants for SOC15-style display register offsets. Each hardware register is represented as a `reg...` macro containing the register offset plus a paired `reg..._BASE_IDX` macro selecting the display base segment used by access helpers.

The chunk contains no functions, structs, enums, or runtime code. Its API surface is entirely macro definitions consumed by DCN401 display, DMUB, IRQ, GPIO, clock, and resource code.

## APIs And Data Provided

- Header guard and licensing metadata:
  - SPDX identifier: `MIT`.
  - Copyright: 2024 Advanced Micro Devices, Inc.
  - Guard begins as `_dcn_4_1_0_OFFSET_HEADER`.
- Register offset macros:
  - Form: `#define regREGISTER_NAME 0x....`.
  - Used as numeric register offsets before adding the segment base.
- Segment-index macros:
  - Form: `#define regREGISTER_NAME_BASE_IDX N`.
  - `BASE_IDX` value `1` is used for DCCG-related registers in the first DCCG blocks.
  - `BASE_IDX` value `2` dominates the remaining display decoder/MMIO blocks in this chunk.
- Address-block comments:
  - Each block is introduced by `// addressBlock: ...` and `// base address: ...`.
  - Comments encode hardware block grouping and instance base, but the actual C API exposed to users is the flat macro namespace.

## Register Groups In This Chunk

- Lines 10-266: DCCG/DISP clock generation.
  - `dcn_dcec_dccg_dccg_dfs_dispdec` and `dcn_dcec_dccg_dccg_dispdec`.
  - Covers `DENTIST_DISPCLK_CNTL`, PHY PLL pixel-clock resync controls, DP/DSC/DPP DTO controls, clock-gating controls, DISPCLK/SOCCLK/SYMCLK controls, OTG pixel-rate controls for OTG0-OTG5, audio DTO controls, VSYNC latch/counter controls, and DCCG test/reset controls.
  - Includes HDMICHARCLK and PHYASYMCLK controls using base index `2` after the main DCCG base-index `1` range.
- Lines 267-832: DMU, DMCUB, RBBMIF, interrupt handler/control, display power gating.
  - `dcn_dcec_dmu_fgsec_dispdec`: DMCUB RBBMIF security control.
  - `dcn_dcec_dmu_rbbmif_dispdec`: RBBMIF timeout/status/interrupt registers.
  - `dcn_dcec_dmu_ihc_dispdec`: GPU timer read/start-position registers, many `DISP_INTERRUPT_STATUS_CONTINUE*` registers, and interrupt destination registers for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC, OTG0-OTG5, DIG, I2C/DDC/HPD, HDCP, DIO, DCIO, AZ, AUX, DSC, and HPO.
  - `dcn_dcec_dmu_dmu_misc_dispdec`: DMU clock, SMU interrupt, deep-sleep allowance, and DMU clock-gating controls.
  - `dcn_dcec_dmu_dc_pg_dispdec`: display power-gating domain config/status registers, DCPG interrupt controls, IP request/status, and memory power request.
  - `dcn_dcec_dmu_dmcub_dispdec`: DMCUB memory-region offsets/tops, code-window registers, interrupt registers, fault-address registers, inbox/outbox rings, timers, scratch registers, GPINT data, memory power, control/reset, host interrupt CSR, and register mailbox messages.
- Lines 833-1062: Display writeback top and color pipeline.
  - `dcn_dcec_wb0_dispdec_dwb_top_dispdec`: DWB clock/memory power, flow-control, window/source dimensions, CRC, output, backpressure, host read, overflow, reset, and debug registers.
  - `dcn_dcec_wb0_dispdec_dwbcp_dispdec`: DWB HDR multiplier, gamut remap matrices, output gamma LUT controls, and RAMA/RAMB piecewise region/slope/offset controls.
- Lines 1063-1201: MMHUBBUB writeback and general MMHUBBUB.
  - `dcn_dcec_mmhubbub_mcif_wb0_dispdec`: MCIF writeback buffer manager state, buffer pitches/statuses, luma/chroma addresses and high parts, arbitration, pstate/self-refresh, QoS, VMID, buffer size/resolution, and timing controls.
  - `dcn_dcec_mmhubbub_mmhubbub_dispdec`: writeback watermarks, MMHUBBUB warmup, minimum TTO, control, SMU watermark control, outstanding counters, memory power, clock/reset, DMU interface error status, client unit ID, and warmup VMID control.
- Lines 1202-1579: HDA/Azalia audio controller, streams, endpoints, and input endpoints.
  - `dcn_dcec_hda_azf0controller_dispdec`: Azalia controller clock gating, audio DTO, DMA controls, RIRB/CORB controls, stream enable/format, converter/channel/status, allocation, FIFO, wall-clock, and debug controls.
  - `dcn_dcec_hda_azf0root_dispdec`: root global capabilities/control/status, CORB/RIRB base/size/pointers, interrupt controls, state-change/status, wake, and wall-clock counter.
  - `dcn_dcec_hda_az_misc_dispdec`: Azalia misc clock/PHY controls.
  - `dcn_dcec_hda_azf0stream0` through `stream15`: repeated two-register stream descriptors at staggered base addresses.
  - `dcn_dcec_hda_azf0endpoint0` through `endpoint7`: repeated two-register endpoint descriptors.
  - `dcn_dcec_hda_azf0inputendpoint0` through `inputendpoint7`: repeated two-register input endpoint descriptors.
- Lines 1580-2083: HUBBUB memory/display fabric and VM request interface.
  - `dcn_dcec_dchubbubl_hubbub_dispdec`: arbitration outstanding limits, saturation/QoS, DRAM state, retraining, urgency/self-refresh/pstate watermarks for sets A and B, MALL controls, surface-check addresses, VTG controls, global timer, reset/clock, performance measurement, timeout detection/interrupt, FMON, and debug.
  - `dcn_dcec_dchubbubl_hubbub_sdpif_dispdec`: SDPIF config, VM physical request, forced IO status, FB/AGP/HBM aperture and offset registers, security/no-alloc controls for pipes and data paths, request-rate limit, memory power, and MCACHE invalidation control.
  - `dcn_dcec_dchubbubl_hubbub_ret_path_dispdec`: return-path memory power, CRC, DCC statistics, compbuf controls, DET controls, decompression status, and debug.
  - `dcn_dcec_dchubbubl_hubbub_vmrq_if_dispdec`: VM context registers for multiple contexts, L2 protection/fault/default-page handling, VM aperture defaults, VM inv-eng controls/ack/status, VM debug/performance, page-table fault address/status, retire/dummy page registers, and requester fault counters.
- Lines 2084-2376: HUBP0, HUBPREQ0, HUBPRET0, cursor0.
  - `dcn_dcec_dcbubp0_dispdec_hubp_dispdec`: viewport, request-size, DCHUBP control, clock, VMPG/MALL, MCACHEID, debug, measurement, and MALL status.
  - `dcn_dcec_dcbubp0_dispdec_hubpreq_dispdec`: surface pitch, VMID, primary/secondary surface addresses and high parts for luma/chroma, surface control/flip/in-use tracking, TTU/QoS, VM aperture/TLB controls, blank/destination/prefetch/vblank/flip/nominal delivery parameters, cursor settings, ref-to-pix frequency, DRQ limit, memory power/status, pstate force, and status registers.
  - `dcn_dcec_dcbubp0_dispdec_hubpret_dispdec`: HUBPRET control, memory power/status, read-line controls/values, underrun status, and arbiter control.
  - `dcn_dcec_dcbubp0_dispdec_cursor0_dispdec`: cursor control, position, hot spots, surface addresses/high parts, size, settings, request sizes, chunking, DST offset, and debug.
- Lines 2377-2614: Start of HUBP1/HUBPREQ1/HUBPRET1.
  - `dcn_dcec_dcbubp1_dispdec_hubp_dispdec`: HUBP1 equivalent of the HUBP0 register group, using base address comment `0x370`.
  - `dcn_dcec_dcbubp1_dispdec_hubpreq_dispdec`: HUBPREQ1 equivalent of HUBPREQ0, also with base address comment `0x370`.
  - `dcn_dcec_dcbubp1_dispdec_hubpret_dispdec`: begins HUBPRET1 at line 2601 and includes only the first six registers in this chunk, ending at `regHUBPRET1_HUBPRET_READ_LINE0_BASE_IDX` on line 2614.

## Control Flow

There is no direct control flow in this header. Control flow is indirect through macro expansion in consumers:

- DCN401 resource construction macros such as `SR`, `SR_ARR`, `SRI`, and `SRI_ARR` combine `reg...` and `reg..._BASE_IDX` values with `ctx->dcn_reg_offsets[seg]` to populate register-address tables.
- DMUB DCN401 code uses a similar `REG_OFFSET_EXP(reg_name)` macro to create concrete register addresses from `BASE(reg..._BASE_IDX) + reg...`.
- Generic SOC15 access helpers in `dm_services.h` add `DCE_BASE.instance[0].segment[reg##_BASE_IDX]` and optional instance offsets when reading or writing registers.

The practical flow is: include this offset header, include the matching shift/mask header, expand a local register-list macro, then later perform reads/writes through helper macros that expect the offset and field metadata to agree.

## State Modeled

The header models static hardware address state, not mutable software state.

- Clock and timing state: DCCG, DISPCLK, DPPCLK, DSCCLK, DP DTO, audio DTO, VSYNC, OTG pixel rate, PHY PLL resync.
- Firmware/controller state: DMCUB memory map, code windows, interrupts, inbox/outbox mailboxes, timers, scratch registers, fault registers, GPINT.
- Interrupt state: display interrupt status/continuation and routing/destination registers.
- Power state: display power-gating domains, DMCUB memory power, DWB/MMHUBBUB/HUBBUB/HUBP/HUBPREQ/HUBPRET memory power.
- Writeback and color state: DWB flow, CRC, output controls, gamut matrices, output gamma LUT and piecewise RAM programming.
- Display memory/VM state: MCIF writeback buffers, HUBBUB watermarks, FB/AGP/HBM aperture, VM contexts, invalidation, page-table fault/debug state.
- Plane/cursor fetch state: HUBP/HUBPREQ surface addresses, flip tracking, TTU/QoS, viewport, prefetch/vblank/nominal delivery, cursor geometry and addresses.
- Audio state: Azalia controller/root/stream/endpoint registers.

## Dependencies

- Must be paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h` for field masks and shifts. Offsets alone do not identify bit fields.
- Included directly by at least:
  - `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn401.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn401/irq_service_dcn401.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_translate_dcn401.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn401/hw_factory_dcn401.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c`
- Depends on consumer-provided base resolution:
  - DC code uses `ctx->dcn_reg_offsets[seg]`.
  - DMUB/IRQ code defines or uses `DCN_BASE__INST0_SEG2`/`BASE(...)`.
  - SOC15 helpers use `DCE_BASE.instance[0].segment[...]`.
- Must remain synchronized with same-generation generated headers for masks/shifts and with hardware register block definitions. Nearby generation families include `dcn_4_2_0_offset.h` and earlier DCN 3.x offset headers, but offsets can differ by generation.

## Risks And Edge Cases

- Macro namespace is flat. Duplicate or generation-mismatched register names can silently bind consumer register tables to the wrong address if the wrong offset header is included.
- `reg..._BASE_IDX` is semantically as important as the offset. A correct offset with the wrong base index yields a wrong final MMIO address.
- Line 43 appears malformed: `regPHYPLLE_PIXCLK_RESYNC_CNTL_BASE_IDX` expands to `1                                                               1`. In normal expression contexts this can become invalid C tokenization (`1 1`) rather than a simple numeric value. This should be checked against the generator or upstream source before relying on that macro.
- This chunk cuts through the middle of the HUBPRET1 block. `regHUBPRET1_HUBPRET_READ_LINE1`, underrun, arbiter, and any following HUBP/HUBPREQ/HUBPRET instances are outside this range.
- Hardware instance patterns are only partially visible. HUBP0 and HUBP1 are present, but later HUBP instances likely appear in later chunks and are required to understand full plane count/register-array sizing.
- Commented address-block base addresses are not enough by themselves to calculate final addresses; consumers add segment bases and sometimes instance offsets.
- Generated register holes are intentional in places, but they are easy to misread as omissions. Examples include DMCUB regions skipping some region IDs, gaps in offset values, and DCCG ranges with non-contiguous offsets.
- Some similarly named audio DTO macros use `MODULE` while adjacent names use `MODULO`; consumers must use exact macro names from local register-list definitions.

## Unresolved Cross-Chunk References

- The closing `#endif` for `_dcn_4_1_0_OFFSET_HEADER` is outside this chunk.
- The rest of the HUBPRET1 address block starts in the next chunk after line 2614.
- Later HUBP/HUBPREQ/HUBPRET/cursor instances are not visible here but are likely needed to complete DCN401 plane and cursor register-array mapping.
- Field-level semantics for every register require `dcn_4_1_0_sh_mask.h`, which is not part of this chunk.
- The C register-list macros that choose which of these defines are actually used live in DCN401 component headers and source files outside this chunk.
- The hardware-origin generation source for these offsets is not present in this header; any suspected typo or offset mismatch must be resolved against the generator/upstream register database.
