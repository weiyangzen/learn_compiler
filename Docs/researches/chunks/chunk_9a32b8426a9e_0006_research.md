# Chunk Research: chunk_9a32b8426a9e_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`
Line range: 12987-15245

## Scope

This chunk is the final slice of the generated DCN 3.1.4 register-offset header. It contains preprocessor `#define` constants for memory-mapped display register offsets and each register's `_BASE_IDX`, not executable C logic. Consumers use these macros through AMDGPU display register helper tables and MMIO access helpers rather than calling APIs defined here.

The range starts inside the `dce_dc_hpo_dp_sym32_enc2_dispdec` address block: line 12987 is only `regDP_SYM32_ENC2_DP_SYM32_ENC_VID_MSA8_BASE_IDX`, whose matching offset macro is in the previous chunk. The range ends at the file's `#endif` on line 15245.

## APIs And Data Defined

The API surface is a generated register-name namespace. Each visible register normally appears as a pair:

- `reg<block>_<register>`: register offset value.
- `reg<block>_<register>_BASE_IDX`: base-index selector used by the AMD display register access layer.

This chunk contains 2,131 `#define reg...` lines: 1 orphan `_BASE_IDX` from the previous block, 1,065 offset macros, and 1,066 base-index macros. Base indices are split between `2` for the HPO DP/HDMI stream encoder area at the beginning of the chunk and `3` for MPC, ABM, DPIA, and HDA/Azalia areas later in the chunk.

Address-block coverage in this chunk:

- Tail of HPO DP SYM32 encoder 2: remaining video MSA, HBLANK, SDP/GSP, audio SDP, metadata packet, stream/VBID/panel replay, CRC, memory-power, and spare registers.
- HPO DP stream encoder 3: clock, input mux, audio control, FIFO status controls, and spare registers.
- APG3, DME8, and VPG8 for HPO DP stream encoder 3: audio packet generator controls/status/CRC/memory power, data-mute engine controls, and generic packet/ISRC/MPEG video packet generator registers.
- HPO DP SYM32 encoder 3: full encoder control, FIFO, double-buffering, pixel format, MSA registers, HBLANK, SDP/GSP packet controls, audio SDP, metadata packet, MSA/VBID/stream/panel replay, CRC, memory-power, and spare registers.
- MPC MPCC0 through MPCC3: top/bottom source selection, OPP assignment, control/state-machine controls, update-lock selection, top/bottom gain, background color, memory power, and status registers.
- MPC MPCC output-gamma blocks `MPCC_OGAM0` through `MPCC_OGAM3`: OGAM controls, LUT index/data/control, RAM A/B start/end/offset/region registers, and gamut remap coefficient/mode registers.
- MPC CFG/OCSC/RMU/perfmon blocks: global clock/reset/CRC/perfmon state, DPP pending status, VUPDATE lock sets, DWB mux, output mux/denorm/clamp, output CSC coefficients for outputs 0-3, RMU mux/control, shaper LUTs, 3D LUT RAM A/B controls, and MPC perfmon counters.
- HPO HDMI stream encoder 0 AFMT, VPG, and DME: HDMI audio formatter info-frame, audio packet, CRC, channel/status, debug, generic-packet, ISRC/MPEG, memory-power, and data-mute engine registers.
- HPO top and DP stream mapper: top-level enable, reset, clock, version, stream-to-link mapper control/status, and stream mux controls.
- HPO perfmon block: HPO clock/performance monitor counter controls, high/low counters, event controls, and test debug/index/data registers.
- OPP ABM0 through ABM3: backlight PWM user/ambient/target/current/final/minimum duty registers, ABM control and lock registers, ACE coefficients/thresholds, histogram/local statistics sampling and results, and master lock.
- DPIA MU RBBMIF: timeout control, timeout disable, and status registers.
- HDA/Azalia controller 1, endpoint 1, and input endpoint 1: CORB/RIRB pointers, controls, status/size, immediate command/response windows, DMA position base, and endpoint immediate-command index/data aliases.

## Control Flow

There is no runtime control flow in this header. The only ordering is the generated register-address layout grouped by `// addressBlock` comments.

Runtime control flow is in consumers that include this header, notably DCN 3.1.4 DMUB, IRQ, DIO stream encoder, resource, and hardware-sequencer code. Those consumers place these `reg...` offset macros into register tables, then call helper macros such as `REG_READ`, `REG_WRITE`, `REG_GET`, `REG_SET`, and `REG_UPDATE`. The helpers combine an offset macro with its `_BASE_IDX` and, when field access is needed, with masks/shifts from `dcn_3_1_4_sh_mask.h`.

The visible register families imply several consumer paths:

- HPO DP/HDMI stream setup programs stream encoders, APG/VPG/DME packet paths, stream mapping, and HPO clocks.
- MPC composition paths program MPCC source selection, blend/gain/background state, output muxes, color-space conversion, output gamma, RMU, 3D LUT, CRC, and perfmon state.
- ABM/backlight paths program OPP adaptive backlight management and read histogram/local-statistics results.
- Audio paths program HDA/Azalia CORB/RIRB and immediate command windows.
- DPIA paths inspect or configure RBBMIF timeout behavior.

## State And Data Effects

This header owns no storage and mutates no software state. Its constants describe hardware register locations. Incorrect values would affect MMIO access in consuming code.

Important state represented by this chunk includes:

- HPO stream state: DP/HDMI stream encoder clocks, input muxes, video MSA, VBID/stream controls, packet generators, panel replay controls, CRC/status, and memory power.
- MPC composition state: MPCC routing between DPP inputs and OPP outputs, per-MPCC blending gains and background colors, MPC output routing, denorm/clamp/CSC, gamma/3D LUT/RMU, CRC, update-lock sets, and perfmon counters.
- ABM/backlight state: PWM duty levels, ambient/user/target/current ABM levels, ACE coefficients, histogram bins/results, local statistics counters, and lock/update state.
- Audio control state: APG/AFMT packet generation, HDA CORB/RIRB DMA rings, immediate command/response registers, and endpoint data/index windows.
- Error/status state: CRC result/status registers, perfmon counters, DPIA RBBMIF timeout status, MPC pending status, MPCC status, APG/VPG status, and HDA command/status registers.

Several names intentionally alias the same offset. For example, Azalia controller 1 defines multiple logical CORB/RIRB and immediate-command names at shared offsets, reflecting different fields within the same hardware register. The header provides offsets only; the companion shift/mask header determines which bits belong to each logical field.

## Dependencies

- `dcn_3_1_4_sh_mask.h` supplies the field-level `__SHIFT` and `_MASK` constants that make these offsets usable for bitfield operations.
- DCN 3.1.4 display code includes this file directly from modules such as `display/dmub/src/dmub_dcn314.c`, `display/dc/irq/dcn314/irq_service_dcn314.c`, and `display/dc/resource/dcn314/dcn314_resource.c`.
- DIO stream encoder code under `display/dc/dio/dcn314/`, MPC code under `display/dc/mpc/`, ABM/OPP code, DMUB service code, IRQ service code, and resource construction tables depend on these macro names matching expected register table layouts.
- The generated naming convention depends on helper macros such as `SR`, `SRI`, `SRII`, `SF`, and `REG_FIELD_LIST` patterns used throughout the AMD display driver.
- Hardware semantics for field values, side effects, status-clear behavior, and valid programming sequences are not documented in this offset header; they come from the ASIC spec, the companion sh/mask header, and consuming driver code.

## Risks And Invariants

- Boundary risk: the chunk begins with an orphan base-index macro for a register whose offset macro is in the previous chunk. Any per-file merged report or parser must combine chunks to reconstruct the complete `DP_SYM32_ENC2` register pair.
- Include-guard risk: this chunk contains the file-ending `#endif`. The matching `#ifndef`/`#define` header guard is at the beginning of the file, outside this range.
- Offset/base pairing is the key invariant. Every complete register macro in this chunk should have a matching `_BASE_IDX`; losing either side breaks table-based MMIO access.
- Base-index selection is part of the ABI to the register helper layer. Mixing HPO base index `2` with later base index `3`, or reusing these offsets with another ASIC generation, can address the wrong MMIO aperture.
- Aliased offsets are intentional for packed hardware registers, especially HDA/Azalia CORB/RIRB/immediate-command registers. Tools must not assume same-offset macros are duplicate mistakes.
- Repeated per-instance blocks rely on stride-like regularity: MPCC instances, OGAM instances, ABM instances, and output CSC groups have strongly patterned offsets. A single generated offset drift can route display planes, color transforms, or backlight controls to the wrong instance.
- Status/ack/control registers can have write side effects in consuming code. This offset header does not distinguish read-only, write-one-to-clear, lock, or destructive control bits.
- Dense color pipeline tables are positional. OGAM, RMU, 3D LUT, shaper LUT, and CSC coefficient registers must remain aligned with the corresponding field masks and table initializers or color output can be wrong without compile-time failure.

## Unresolved Cross-Chunk References

- The beginning of `dce_dc_hpo_dp_sym32_enc2_dispdec`, including the offset macro paired with line 12987, is in the previous chunk.
- Earlier instances of the same generated families are outside this chunk, including DP stream encoders/APG/DME/VPG blocks before instance 3, HDMI stream encoder blocks beyond or before instance 0, and other display-controller blocks in the first 12,986 lines.
- The companion `dcn_3_1_4_sh_mask.h` is required to resolve field widths, shifts, and masks for all offsets listed here.
- Consuming register table definitions and programming sequences are outside this chunk, so the exact runtime order for programming HPO, MPC, ABM, DPIA, and HDA registers is not visible here.
- ASIC-level definitions of enumerated field values, reset values, access permissions, and write side effects are not visible in this generated offset table.
