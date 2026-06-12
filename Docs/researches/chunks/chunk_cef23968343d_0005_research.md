# Chunk Research: chunk_cef23968343d_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`
Line range: 10418-13010

## Scope

This chunk is a generated-style register offset header segment for AMD DCN 3.5 display hardware. It contains only preprocessor constants: register offset macros named `reg...` and paired `reg..._BASE_IDX` macros that identify the register aperture/base index. There are no functions, structs, enums, local variables, or executable C statements in this range.

The slice starts inside the `PWRSEQ0` register block at `regPWRSEQ0_DC_GPIO_PWRSEQ_CTRL_BASE_IDX` and continues through the beginning of the `dce_dc_mpc_mpc_cfg_dispdec` block, ending at `regMPC_CRC_RESULT_GB`.

## API Surface

The public surface is the macro namespace exported by this header. In this line range there are 2,377 `#define` lines: 1,189 register offset definitions and 1,188 `_BASE_IDX` companion definitions. The single mismatch is caused by a duplicate `regAPG1_APG_PACKET_CONTROL` definition at lines 11560-11561.

Major macro groups visible in this chunk:

- Power sequencing and panel/backlight PWM: tail of `PWRSEQ0`, full `PWRSEQ1`.
- DSC compressor instances `DSC0` through `DSC3`: top control, DSCCIF config, DSCC config/status/interrupts, PPS config registers `0..22`, memory power, error/stat counters, rate buffer fullness, and debug bus rotation.
- DSC perfmon instances `DC_PERFMON19` through `DC_PERFMON22`.
- Display writeback `DWB` and `FC` blocks: clock/memory power, flow control, source/window size, update control, CRC, output control, backpressure, host read, overflow, soft reset, HDR/gamut remap, OGAM LUT and RAM A/B region controls.
- DCHVM host virtualization/memory/IOMMU control.
- HPO DisplayPort stream encoder instances 0-3: `DP_STREAM_ENC`, `APG`, `DME`, `VPG`, `DP_SYM32_ENC`, link encoder for instances 0-1 in this range, and DPHY SYM32 blocks for instances 0-1.
- MPC composition blocks: `MPCC0` through `MPCC3`, MPCC OGAM instances `0..3`, and the beginning of MPC global config/CRC registers.

All register definitions in the DC display/HPO/DSC/DWB/HVM part use `_BASE_IDX 2`. The MPC/MPCC and MPCC OGAM part switches to `_BASE_IDX 3`, starting at `regMPCC0_MPCC_TOP_SEL_BASE_IDX`.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

- `addressBlock` comments group contiguous macro runs by hardware block and nominal base address.
- Register offsets generally increase monotonically within a block, with gaps where undocumented or unused addresses are omitted.
- Repeated hardware instances use the same register naming pattern with instance-specific prefixes and shifted offset ranges.

Consumers impose control flow externally by including this header and passing these macros into AMDGPU/DC register access helpers, register tables, or generated register-list initializers.

## State Modeled

Although the chunk contains no C state, the macros map to mutable hardware state:

- Panel power, GPIO power-sequence, and backlight PWM control/state.
- DSC state including configuration, PPS payload registers, interrupt/status bits, memory power, compression error metrics, rate buffer fullness, and debug selection.
- Perfmon counter state for DSC and writeback blocks.
- DWB capture/output pipeline state including flow control, CRC, HDR multiplier, gamut-remap matrices, and OGAM LUT/RAM parameters.
- HPO DP output state including stream encoder mux/audio/clock FIFO controls, audio packet generator state, generic packet/VPG state, DME control, symbol encoder MSA/SDP/video/CRC/panel replay/symbol count state, and DPHY training/VC/SAT/CRC/error counters.
- MPC blending/composition state including MPCC input selection, OPP assignment, blend gains, background color, update lock selection, MPCC memory power/status, per-MPCC OGAM LUT/RAM and gamut-remap matrices, and global MPC clock/reset/CRC selection.

## Dependencies

This file depends on generated ASIC register naming conventions used throughout AMD DC headers:

- Consumers expect every non-`_BASE_IDX` register macro to have a same-prefix `_BASE_IDX` macro.
- The numeric offset values are meaningful only with the base index dispatch used by the AMD register access layer. In this chunk, base index `2` and base index `3` must be routed to different register address spaces.
- Field masks/shifts are not defined here. Correct bit-level programming depends on companion mask/shift headers for the same DCN 3.5 ASIC register set.
- The repeated instance layout depends on adjacent chunks for earlier/later instances and for complete block coverage. This chunk begins after the start of `PWRSEQ0` and ends before the full `MPC` config block is listed.

## Risks

- The duplicate `#define regAPG1_APG_PACKET_CONTROL 0x3707` is harmless to the C preprocessor because the replacement text is identical, but it is a risk for parsers, documentation generators, or scripts that assume one macro definition per symbol.
- Chunk boundaries split logical hardware blocks: `PWRSEQ0` is already in progress at line 10418, and `MPC` global config continues after line 13010. A per-file summary must merge across neighboring chunks to avoid treating these as complete local blocks.
- The base index transition from `2` to `3` is operationally important. Using the right offset with the wrong base index would target the wrong MMIO space.
- Register names are highly patterned but not fully uniform across blocks. For example, DME instances are numbered `6..9` while their enclosing HPO stream encoder instances are `0..3`, so code that derives one instance number from the other by string matching can be wrong.
- Offset gaps are intentional in generated register maps. Consumers should not infer absent registers from numeric gaps without checking the authoritative hardware description.

## Unresolved Cross-Chunk References

- The start of `PWRSEQ0` is outside this chunk; earlier lines likely define `regPWRSEQ0_DC_GPIO_PWRSEQ_EN` and `regPWRSEQ0_DC_GPIO_PWRSEQ_CTRL`.
- The full `MPC` global configuration block continues after line 13010; only clock, reset, CRC control/select, `MPC_CRC_RESULT_AR`, and the first line for `MPC_CRC_RESULT_GB` are visible here.
- Companion mask/shift definitions for these offsets are not in this chunk and must be resolved in the matching `*_mask.h` or related generated headers.
- Runtime use sites are outside this header. The chunk itself does not reveal which DCN 3.5 driver paths program each register, only the macro API they can use.
