# Chunk Research: chunk_feb8d370c420_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`  
Line range: 4771-7157

## Scope

This chunk is a middle slice of the generated AMD DCN 2.0.0 shift/mask register header. It contains only preprocessor constants: `*_SHIFT` bit positions and `*_MASK` bit masks for display interrupt status, interrupt destination routing, writeback/capture, writeback scaler, writeback performance monitor, MCIF writeback buffer management, and the beginning of MMHUBBUB control fields.

There are no functions, structs, enums, includes, or executable statements in this range. The public API is the set of macro names and numeric constants consumed by AMDGPU display code and generated register access helpers.

## APIs And Data Defined

- Completes the visible tail of `DISP_INTERRUPT_STATUS_CONTINUE22` from the previous chunk, including DCPG domain 8-15 power-up/down status masks, ABM0 ready/update bits, OTG0-5 vertical-update-no-lock bits, and the continuation bit to `DISP_INTERRUPT_STATUS_CONTINUE23`.
- Defines GPU timer start-position fields for display pipes: `DC_GPU_TIMER_START_POSITION_VREADY`, `DC_GPU_TIMER_START_POSITION_FLIP`, `DC_GPU_TIMER_START_POSITION_V_UPDATE_NO_LOCK`, and `DC_GPU_TIMER_START_POSITION_FLIP_AWAY`. The VREADY/V_UPDATE groups cover D1-D6, while FLIP/FLIP_AWAY cover D1-D8.
- Defines `DISP_INTERRUPT_STATUS_CONTINUE23` and `DISP_INTERRUPT_STATUS_CONTINUE24`, extending interrupt status coverage to DCPG domains 16-21, DSC0-5 input underflow/core error/perfmon events, DMCUB timer/inbox/outbox/general-data/fault events, and the continuation bit to later status registers.
- Defines interrupt destination routing macros for many display blocks: `DCCG_INTERRUPT_DEST`, `DMU_INTERRUPT_DEST`, `DCPG_INTERRUPT_DEST`, `DCPG_INTERRUPT_DEST2`, `MMHUBBUB_INTERRUPT_DEST`, `WB_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST`, `DCHUB_PERFCOUNTER_INTERRUPT_DEST`, `DCHUB_INTERRUPT_DEST2`, `DPP_PERFCOUNTER_INTERRUPT_DEST`, `MPC_INTERRUPT_DEST`, `OPP_INTERRUPT_DEST`, `OPTC_INTERRUPT_DEST`, `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST`, `DIG_INTERRUPT_DEST`, `I2C_DDC_HPD_INTERRUPT_DEST`, `DIO_INTERRUPT_DEST`, `DCIO_INTERRUPT_DEST`, `HPD_INTERRUPT_DEST`, `AZ_INTERRUPT_DEST`, `AUX_INTERRUPT_DEST`, and `DSC_INTERRUPT_DEST`.
- Defines writeback/capture block fields under `addressBlock: dce_dc_wb0_dispdec_cnv_dispdec`: `WB_ENABLE`, `WB_EC_CONFIG`, `CNV_MODE`, `CNV_WINDOW_START`, `CNV_WINDOW_SIZE`, `CNV_UPDATE`, `CNV_SOURCE_SIZE`, converter CRC/debug fields, `WB_DEBUG_CTRL`, `WB_DBG_MODE`, `WB_HW_DEBUG`, `WB_SOFT_RESET`, and warm-up controls.
- Defines writeback scaler fields under `addressBlock: dce_dc_wb0_dispdec_wbscl_dispdec`: coefficient RAM select/data, scaler mode, tap counts, destination size, horizontal/vertical scale ratios and filter init values, round offsets, overflow/conflict status and ACKs, test CRCs, backpressure counters, output clamps, outside-pixel strategy, and test debug access.
- Defines writeback performance monitor fields under `addressBlock: dce_dc_wb0_dispdec_wb_dcperfmon_dc_perfmon_dispdec`: `DC_PERFMON3_PERFCOUNTER_*`, `DC_PERFMON3_PERFMON_*`, counter state selectors, run/stop controls, interrupt status/ACK bits, and counter value low/high fields.
- Defines MCIF writeback channel 0 fields under `addressBlock: dce_dc_mmhubbub_mcif_wb0_dispdec`: buffer manager control/status, four-buffer status/status2 groups, arbitration, SCLK change, debug index/data, Y/C addresses and offsets, VCE control, p-state watermark/control, client watermark, clock gating, warm-up, self-refresh, QoS, security level, luma/chroma sizes, high address bytes, and per-buffer resolution.
- Defines the same generated MCIF writeback channel 1 family under `addressBlock: dce_dc_mmhubbub_mcif_wb1_dispdec`, except this visible range does not include a `MCIF_WB1_MCIF_WB_SECURITY_LEVEL` group analogous to the WB0 group.
- Starts MMHUBBUB fields under `addressBlock: dce_dc_mmhubbub_mmhubbub_dispdec`: `WBIF0_MISC_CTRL`, `WBIF0_SMU_WM_CONTROL`, outstanding counters, `VGA_SRC_SPLIT_CNTL`, `MMHUBBUB_MEM_PWR_STATUS`, `MMHUBBUB_MEM_PWR_CNTL`, and the `*_SHIFT` half of `MMHUBBUB_CLOCK_CNTL`.

## Control Flow

There is no runtime control flow in this chunk. The only structural pattern is generated declaration order: each register comment is followed by all visible `__SHIFT` macros for its fields, then all visible `_MASK` macros for the same fields.

Runtime behavior is indirect. Driver code includes this header and uses these constants to compose register read-modify-write operations, decode hardware status bits, route interrupts, acknowledge events, configure writeback/capture, set scaler coefficients, program MCIF buffer addresses, and manage MMHUBBUB clocks or memory power states.

## State And Data Effects

- The chunk itself has no mutable storage and no side effects.
- The macros define hardware ABI values. A `*_SHIFT` value is a bit position; the matching `_MASK` value identifies the field width and location in a 32-bit register.
- Interrupt status and destination groups represent hardware-observed state and routing policy. Status fields include continuation bits that link chains of status registers.
- Writeback and scaler groups affect capture enablement, source/window dimensions, stereo/interlace fields, frame-capture state, coefficient RAM contents, CRC/debug state, clamp values, overflow ACKs, and backpressure counters.
- Perfmon groups control and observe performance counters, including active state, counted-value type, run-enable sources, count-off behavior, interrupt enable/status/ACK bits, and high/low counter readback.
- MCIF writeback groups expose buffer manager state for four Y/C buffers per channel, including active/disabled/locked state, next-buffer selection, field/eye flags, line counters, overrun and frame/line error bits, buffer addresses, VMID, address-fence enable, p-state and QoS controls, and Trusted Memory Zone related fields in the per-buffer status2 registers.
- MMHUBBUB groups expose write-combine, SMU watermark-change handshaking, outstanding request counters, VGA split selection, memory power state/control, and clock-gate override fields.

## Dependencies

- This header depends on generated sibling DCN 2.0.0 register offset headers that define the actual register addresses. The macros in this chunk are field layouts only.
- Consumers are expected to use local AMDGPU register helper macros/functions, commonly combining these constants with register addresses to read, write, mask, and shift fields.
- Numeric encodings depend on the DCN 2.0.0 hardware specification and the generator that produced `dcn_2_0_0_sh_mask.h`; the source range contains no independent validation of field widths or semantics.
- Interrupt destination and status fields depend conceptually on the display interrupt handler/IH routing code, DMCUB/DMU firmware interface, DCPG power-gating code, OTG timing code, DSC error/perfmon handling, DIO/AUX/HPD/I2C connector paths, and audio endpoint handling.
- Writeback, WBSCL, perfmon, MCIF, and MMHUBBUB fields depend on surrounding display writeback/capture, memory hub, power management, SMU watermark, and performance monitoring code outside this file.

## Risks And Invariants

- The chunk begins inside `DISP_INTERRUPT_STATUS_CONTINUE22`; the earlier `__SHIFT` definitions for that register are partly outside the requested range. Merging or reviewing this chunk alone can miss the full field set.
- The chunk ends inside `MMHUBBUB_CLOCK_CNTL`; the matching `_MASK` definitions for that register are in the next chunk. The register definition is incomplete in this slice.
- Macro names are the stable API. Renaming generated identifiers, changing spelling, or normalizing repeated names such as `*_MASK_MASK` would break consumers.
- Numeric stability is critical. Any changed shift or mask value can silently misprogram hardware fields, route interrupts incorrectly, fail to clear/ACK status bits, or corrupt writeback buffer programming.
- Many fields are one-bit interrupt enable/status/ACK or reset/control bits. Treating status, enable, and ACK masks interchangeably would be unsafe even when their bit positions are adjacent.
- Several groups are repeated by instance, especially OTG0-5, DSC0-5, AUX1-6, HPD1-6, endpoint0-7, MCIF_WB0/1, and MCIF buffer 1-4. Instance copy/paste errors would compile cleanly but target the wrong hardware block.
- Address and size fields span luma/chroma, low/high address parts, offsets, pitches, and per-buffer resolutions. Consumers must preserve the expected split fields rather than assuming a single flat address or dimension register.
- Some masks use the high bit or full 32-bit width, such as `0x80000000L` and `0xFFFFFFFFL`; signedness assumptions in consumers can create bugs if values are not handled as unsigned register masks.
- The WB0/WB1 MCIF sections are similar but not exactly identical in this range: WB0 includes `MCIF_WB0_MCIF_WB_SECURITY_LEVEL`, while no corresponding WB1 security-level register appears before the WB1 section ends.

## Unresolved Cross-Chunk References

- The beginning of `DISP_INTERRUPT_STATUS_CONTINUE22`, including its register comment and early field shifts, is in the previous chunk.
- `DISP_INTERRUPT_STATUS_CONTINUE24` does not show a continuation bit in this range; whether later status registers continue is outside this slice.
- `MMHUBBUB_CLOCK_CNTL` is cut off after the visible `__SHIFT` definitions; its `_MASK` definitions and following MMHUBBUB registers are in the next chunk.
- Register address definitions, enum values for field contents, and helper APIs that consume these shift/mask macros are not present in this source range.
- No generator metadata, tests, static assertions, or hardware spec references are visible here to prove that the masks match field widths or that repeated instance groups remain synchronized.
