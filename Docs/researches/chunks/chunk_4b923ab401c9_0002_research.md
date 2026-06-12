# Chunk Research: chunk_4b923ab401c9_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_d.h`
Line range: 3031-6044

## Scope

This chunk is a generated-style DCE 11.2 register address header slice. It contains only C preprocessor `#define` constants mapping symbolic AMD display-controller register names to MMIO register offsets. It has no functions, structs, enums, includes, or executable statements in the requested range.

The range starts in the middle of the `UNIPHY_MACRO_CNTL_RESERVED` address block and ends in the middle of the DisplayPort multi-stream secondary allocation table (`DP_MSE_SAT*`) block, so it is not a standalone register family boundary.

## APIs And Data Defined

- The public surface of this chunk is a large set of `mm...` register-address macros.
- The macros are untyped integer constants, generally hexadecimal register offsets such as `0x1a00`, `0x4a00`, or `0x4ad2`.
- The chunk defines both generic aliases and instance-specific aliases. For example, a generic DCP register such as `mmGRPH_ENABLE` maps to the DCP0 offset, while `mmDCP0_GRPH_ENABLE` through `mmDCP5_GRPH_ENABLE` map the same logical register across six display controller pipes.
- Repeated instance patterns are visible:
  - `DCP0..DCP5` offsets use pipe bases `0x1a00`, `0x1c00`, `0x1e00`, `0x4000`, `0x4200`, and `0x4400` plus each register's local offset.
  - `DIG0..DIG8` and `DP0..DP8` offsets use encoder/link bases around `0x4a00`, `0x4b00`, `0x4c00`, `0x4d00`, `0x4e00`, `0x4f00`, `0x5400`, `0x5600`, and `0x5700`.
  - `DCIO_UNIPHY0..7` aliases in the visible opening lines continue a UNIPHY lane/register-bank pattern from the previous chunk.

Major register families visible in this chunk include:

- Tail of `UNIPHY_MACRO_CNTL_RESERVED156..159` aliases for DCIO UNIPHY instances.
- `DCRX_PHY_MACRO_CNTL_RESERVED0..379` and `DPHY_MACRO_CNTL_RESERVED0..63` reserved PHY macro address ranges.
- DCP graphics plane setup: `GRPH_ENABLE`, `GRPH_CONTROL`, surface addresses, pitch, x/y offsets, viewport start/end, update, flip, interrupt, DFQ, compression, outstanding request, XDMA recovery, and underflow registers.
- DCP color pipeline registers: input gamma, prescale, input/output CSC matrices, common matrices, denorm, output round/clamp, color keying, degamma, gamut remap, spatial dither, DC LUT, DCP CRC, regamma LUT and region controls, and alpha control.
- Cursor registers: `CUR_CONTROL`, cursor surface address/high, size, position, hot spot, colors, update, request filtering, and stereo control.
- DCP debug and MMU-related registers: `DVMM_PTE_CONTROL`, `DCP_DEBUG*`, `DCP_DVMM_DEBUG`, test debug index/data, GSL control, and line-buffer chunk gap.
- DIG frontend/backend, HDMI/AFMT, TMDS, and encoder test/debug registers.
- DMCU microcontroller registers: firmware address/checksum, ERAM/IRAM access, interrupt routing, scratch, master/slave communication registers, perfmon interrupt routing, and DPRX interrupt routing.
- DisplayPort link, main stream attributes, DPHY training/CRC/fast-training/HBR2 pattern registers, MSA timing override registers, secondary packet/audio timestamp/framing registers, and the beginning of MST MSE rate/SAT registers.

## Control Flow

There is no direct control flow in this chunk. Runtime behavior is created by other driver code that includes this header and uses these symbols in register read/write helpers.

Typical consuming control flow is expected to be:

- Select a display pipe, encoder, UNIPHY, or DP link instance.
- Resolve the appropriate generic or instance-specific `mm...` macro.
- Pass the constant offset to AMDGPU/DC register access macros or helper functions.
- Use companion bit mask and shift definitions from sibling generated headers to encode or decode register fields.

Because these are preprocessor constants, selection of generic versus instance-specific aliases occurs at compile time in consuming code or through local tables built elsewhere.

## State And Data Effects

- This chunk declares no storage and mutates no state by itself.
- The constants identify hardware state owned by the DCE display engine. Writes through these addresses can affect scanout, flips, cursor presentation, color transforms, audio/infoframe packetization, DMCU firmware communication, DisplayPort link training, and MST secondary packet scheduling.
- Read-oriented symbols expose status and debug state, including active surface addresses, CRC results, interrupt status, DFQ status, DP DPHY training status, MST CRC/status, DMCU status, and test/debug data windows.
- Several address pairs imply low/high 64-bit physical address programming, including graphics primary/secondary/compression/recovery surface addresses and cursor surface address high registers. Consumers must program those consistently.

## Dependencies

- The chunk depends on the broader header guard and license/header context at the top of `dce_11_2_d.h`, outside the requested range.
- Consumers depend on the naming convention used by AMDGPU display code: `mm` prefixes are register address symbols, while separate `_SHIFT`, `_MASK`, or field headers usually describe bit layout.
- Correct use depends on DCE 11.2 hardware register layout. These offsets are ASIC-specific and should not be mixed with other DCE/DCN generations unless compatibility has been explicitly established.
- Instance-specific aliases depend on stable pipe/link numbering. DCP macros cover six pipes (`DCP0..DCP5`), while DIG/DP macros cover nine front-end/link instances (`DIG0..DIG8`, `DP0..DP8`).
- Register access helpers elsewhere must know whether a given offset is valid for the active ASIC, display pipe count, link count, and power-gating state.

## Risks And Invariants

- The main invariant is address accuracy. Any single changed value can redirect a read/write to the wrong hardware register, with possible display corruption, failed modesets, bad link training, interrupt misrouting, or firmware communication failures.
- Generic aliases such as `mmGRPH_ENABLE`, `mmDIG_FE_CNTL`, and `mmDP_LINK_CNTL` map to instance 0. Code that intends to access another pipe/link must use the matching instance-specific macro or an established indexed register table.
- The repeated address strides are meaningful but not fully uniform across all banks. DCP3 starts at `0x4000` rather than continuing the low `0x200` stride after DCP2, and DIG/DP instance bases skip from `0x5400` to `0x5600`. Consumers should not infer instance offsets with ad hoc arithmetic unless that pattern is already validated for the register family.
- Reserved PHY ranges (`DCRX_PHY_MACRO_CNTL_RESERVED*`, `DPHY_MACRO_CNTL_RESERVED*`, and tail `UNIPHY_*_RESERVED*`) may still be required for generated completeness or low-level bring-up/debug flows. Renaming or pruning them can break code that references reserved address names for workarounds.
- Indexed debug/data registers (`DCP_TEST_DEBUG_INDEX/DATA`, `DIG_FE_TEST_DEBUG_INDEX/DATA`, `DMCU_TEST_DEBUG_INDEX/DATA`) require ordered access sequences outside this chunk; using the data register without setting the index can read/write unintended debug state.
- Interrupt status/control definitions in this chunk are only addresses. Correct clear, mask, and routing semantics are in field definitions and consuming code.
- DMCU communication registers imply host/uC mailbox state. Incorrect ordering around command/data/control registers could desynchronize firmware communication, but that protocol is outside this range.
- DisplayPort link-training and MST scheduling registers are tightly coupled to DP AUX/link state managed elsewhere. Address macros alone do not validate lane count, link rate, stream allocation, or timing constraints.

## Unresolved Cross-Chunk References

- Lines before 3031 contain the beginning of the `UNIPHY_MACRO_CNTL_RESERVED` block, including earlier reserved indices and the first line(s) for `RESERVED156`.
- Lines after 6044 continue the `DP_MSE_SAT0` instance list and define subsequent MST secondary allocation, status, and related DisplayPort registers.
- Bit field definitions for all registers in this chunk are outside this file/range, likely in sibling generated shift/mask headers.
- Register access wrappers and tables that consume these macros are outside this chunk, so actual call sites, locking, power sequencing, and hardware generation guards are unresolved here.
- Any generator or upstream source used to produce these register offsets is not visible in the requested range.
