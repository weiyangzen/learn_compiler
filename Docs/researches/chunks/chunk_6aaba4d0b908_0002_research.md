# Chunk Research: chunk_6aaba4d0b908_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_0_d.h`
Line range: 3030-6045

## Scope

This chunk is a declarative register-address slice from the AMD DCE 11.0 ASIC register header. It contains only preprocessor constants, almost all in the `mm*` memory-mapped register namespace plus several `ix*` indexed-register constants near the end. There are no functions, structs, or executable statements.

The slice starts mid-family at `mmDCP2_DVMM_PTE_CONTROL`, after the generic, DCP0, and DCP1 aliases were defined in the previous chunk, and ends mid-family at `ixCRT0F`, with additional CRT, graphics, attribute, and VGA registers continuing in the next chunk.

## APIs Defined In This Chunk

The public API surface is the set of C preprocessor macros consumed by AMDGPU display code through register access helpers. Each macro maps a symbolic register name to a numeric DCE 11.0 register offset.

- DCP/graphics plane registers, lines 3030-3376: completes `DVMM_PTE_CONTROL` aliases for DCP2-DCP5, then defines DCP CRC, PTE arbitration, debug, flip-rate, GSL, stereo flip, hardware rotation, XDMA underflow, regamma LUT/control, alpha control, and surface-counter registers. Most families have one generic `mmDCP_*`, `mmGRPH_*`, `mmREGAMMA_*`, or similar alias at the DCP0 address and per-instance aliases `mmDCP0_*` through `mmDCP5_*`.
- DIG/HDMI/AFMT/TMDS encoder registers, lines 3377-4276: defines digital front-end, CRC, test-pattern, FIFO, prescale, scaler, HDMI control/status, AFMT audio/infoframe, TMDS control/sync, DIG mode/clock/lane/debug, and DIG front-end debug registers. These use a generic alias and per-DIG instance aliases `mmDIG0_*` through `mmDIG8_*`.
- DMCU and host/uC communication registers, lines 4277-4336: defines display microcontroller control/status, firmware address/checksum, ERAM/IRAM access, interrupt masks/statuses/selectors, master/slave communication mailboxes, performance-monitor interrupt routing, and DPRX interrupt routing registers.
- DP and AUX registers, lines 4337-5076: defines DisplayPort link, stream, MSA, timing, secondary stream, stuffing, training, DPHY, AUX, interrupt, debug, and DPCD-style indexed aliases. Per-link aliases are mostly `mmDP0_*` through `mmDP8_*`; `mmDP7_DP_DPHY_FAST_TRAINING_STATUS` is visibly absent from the otherwise repeated DP instance matrix.
- DVO and FBC registers, lines 5077-5124: defines DVO enable/source/output/sync/memory-register constants and frame-buffer-compression control/status/indirection tags.
- FMT registers, lines 5125-5275: defines formatter bit depth, control, dithering, clamping, dynamic expansion, CRC, debug, and indexed debug constants. Formatter aliases cover `mmFMT0_*` through `mmFMT5_*`.
- LB/MVP/LBV registers, lines 5276-5591: defines line-buffer format, memory, vline/vblank, sync reset, keyer, debug, data-format, and memory test registers for `mmLB0_*` through `mmLB5_*`; also defines multi-view plane and LBV registers plus MVP debug indexes.
- SCL and SCLV registers, lines 5592-5862: defines scaler coefficient RAM, tap/mode/control, bypass, replicate, automatic mode, horizontal/vertical filter ratios and init values, viewport, overscan, mode-change detection, debug, and test-debug registers. `mmSCL0_*` through `mmSCL5_*` mirror the main SCL block; `mmSCLV_*` provides a separate video/scaler variant at the 0x4670 range, including luma/chroma viewport and chroma filter aliases.
- Color-management registers, lines 5863-5941: defines color-management update, input/output CSC coefficient registers, prescale, denorm clamp, gamma correction LUT/PWL region registers, FIFO error registers, input-gamma LUT programming, bandwidth offsets, and debug/test-debug constants.
- UNP registers, lines 5942-6001: defines unpacker graphics enable/control, luma/chroma surface addresses, pitch, offsets, viewport extents, update, in-use addresses, DVMM PTE control/arbitration, interrupts, flip/CRC, rotation, debug, and test-debug registers.
- Legacy VGA and indexed constants, lines 6002-6045: begins the VGA register alias region with general, feature-control, status, DAC, sequencer, and CRTC index/data ports, plus `ixSEQ00`-`ixSEQ04` and `ixCRT00`-`ixCRT0F`.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is normal preprocessor substitution: code that includes this header can pass a macro such as `mmDP0_DP_LINK_CNTL` or `mmSCL3_SCL_MODE` into AMDGPU register read/write macros, where the integer value becomes the hardware register offset.

The repeated generic-plus-instance pattern is important for downstream control flow outside this file. Driver code can either address a known instance directly through an instance-specific macro, or use generic register-list code that relies on separately defined instance mappings and offsets in sibling headers.

## State

The chunk describes hardware state rather than owning software state. The constants point to stateful DCE display blocks:

- DCP state for graphics surfaces, CRC capture, regamma tables, DVMM/PTE behavior, rotation, underflow detection, and debug access.
- Encoder state for DIG/HDMI/AFMT/TMDS/DP link setup, stream timing, audio/infoframe packets, training, test patterns, FIFO/debug status, and AUX transactions.
- DMCU state for firmware memory, interrupt routing, host/uC command mailboxes, and performance/DPRX events.
- Pipe state for FMT, LB, MVP, SCL, SCLV, color management, and UNP blocks, including LUTs, coefficient RAMs, CSC matrices, gamma/PWL tables, surface addresses, viewport dimensions, and interrupt/debug status.
- Legacy VGA indexed state through CRTC, sequencer, DAC, and general/status aliases.

Several macro names alias the same numeric address intentionally. For example, generic block names often equal instance 0, and VGA read/write/index/data aliases share port offsets. Consumers must interpret the same offset according to the selected hardware block and access path.

## Dependencies

This header depends on the broader AMDGPU register-header convention:

- Sibling generated headers, especially `dce_11_0_sh_mask.h` and related offset/index headers, provide bit masks, shifts, base-index metadata, or register-field definitions used with these `mm*` constants.
- AMDGPU display register helpers and macros such as register read/modify/write wrappers consume these symbolic offsets; this file does not define those helpers.
- The numeric values are hardware ABI for DCE 11.0 ASICs. They must match the silicon register map and the generated naming scheme expected by the rest of `drivers/gpu/drm/amd`.
- This chunk relies on adjacent chunks for complete families: the DCP `DVMM_PTE_CONTROL` family begins before line 3030, and the legacy VGA indexed-register family continues after line 6045.

## Risks

- Off-by-one or missing instance aliases can silently program the wrong display engine. The repeated blocks are mechanically patterned, but some families are not perfectly rectangular, such as the visible absence of one DP7 fast-training-status alias.
- Generic aliases usually point to instance 0. Code that assumes a generic macro is instance-independent can accidentally touch only DCP0, DIG0, DP0, FMT0, LB0, or SCL0.
- Several registers are write-sensitive hardware controls or indirect-index/data pairs, including LUTs, coefficient RAMs, DMCU RAM access, AUX, and legacy VGA ports. Incorrect ordering by consumers can corrupt display state even though this header itself has no logic.
- The chunk contains intentional address sharing and non-monotonic ordering, such as `mmUNP_PIPE_OUTSTANDING_REQUEST_LIMIT` appearing before lower-valued UNP registers and VGA aliases sharing offsets. Automated validators should not treat duplicate or out-of-order values as automatically erroneous.
- Because the file is generated-style hardware data, hand edits are high risk. A typo in either the macro name or address compiles cleanly but can cause runtime display failures.

## Unresolved Cross-Chunk References

- Lines before 3030 define the start of DCP color/LUT/CRC and `DVMM_PTE_CONTROL` aliases; this chunk begins after `mmDCP0_DVMM_PTE_CONTROL` and `mmDCP1_DVMM_PTE_CONTROL`.
- Lines after 6045 continue the legacy CRT index list and add graphics-controller, attribute-controller, and further VGA control registers. Any full report should merge this chunk with the following VGA continuation to describe that legacy register set completely.
- Bit meanings for all registers are outside this `_d.h` address header and must be resolved through the matching `_sh_mask.h` file or hardware documentation.
- Call-site behavior, locking, sequencing, and power/display-pipe ownership are not visible here; they are determined by AMDGPU display code that includes these constants.
