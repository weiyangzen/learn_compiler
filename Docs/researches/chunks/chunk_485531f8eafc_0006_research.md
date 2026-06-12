# Chunk Research: chunk_485531f8eafc_0006

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`
Line range: 13011-15279

## Scope

This chunk is a generated AMD DCN 3.5 register-offset header slice. It contains only preprocessor constants of the form `reg*_BASE_IDX` and `reg*` offset values, plus address-block comments. There are no C functions, data structures, statements, or runtime control-flow constructs in this range.

The chunk starts in the tail of `dce_dc_mpc_mpc_cfg_dispdec` and runs through the final DIO/DIG register blocks and the file closing `#endif`. Because the first visible line is `regMPC_CRC_RESULT_GB_BASE_IDX`, the associated `regMPC_CRC_RESULT_GB` definition and the address-block comment are in the previous chunk.

## APIs And Provided Symbols

The public surface is a large set of C preprocessor macros consumed by AMDGPU DC display code. Each hardware register normally has:

- `reg<NAME>`: a register offset value.
- `reg<NAME>_BASE_IDX`: a base-index selector used with AMD register access tables/macros.

Visible address blocks and notable macro families:

- Tail of `dce_dc_mpc_mpc_cfg_dispdec`, base `0x0`, visible lines 13011-13067: MPC CRC/perf/status/vupdate-lock and `regMPC_DWB0_MUX`. All visible MPC cfg base indexes are `3`.
- `dce_dc_mpc_mpc_ocsc_dispdec`, base `0x0`, lines 13070-13209: MPC output mux, denorm clamp/control, and per-output CSC coefficient/mode registers for outputs 0-3. Base indexes are `3`.
- `dce_dc_mpc_mpc_dcperfmon_dc_perfmon_dispdec`, base `0x17e1c`, lines 13212-13231: `DC_PERFMON15` counter control/state/value registers. Base indexes are `3`.
- `dce_dc_hpo_hdmi_stream_enc0_afmt_afmt_dispdec`, base `0x2646c`, lines 13234-13275: `AFMT5` HDMI audio/metadata packet, 60958 channel status, CRC, interrupt/status, source, and memory-power registers. Base indexes are `3`.
- `dce_dc_hpo_hdmi_stream_enc0_vpg_vpg_dispdec`, base `0x264c4`, lines 13278-13299: `VPG5` generic packet access/data, frame/immediate update, status, memory-power, ISRC, and MPEG info registers. Base indexes are `3`.
- `dce_dc_hpo_hdmi_stream_enc0_dme_dme_dispdec`, base `0x264f0`, lines 13302-13307: `DME5_DME_CONTROL` and memory control. Base indexes are `3`.
- `dce_dc_hpo_hpo_top_dispdec`, base `0x2790c`, lines 13310-13315: HPO top clock and hardware control. Base indexes are `3`.
- `dce_dc_hpo_dp_stream_mapper_dispdec`, base `0x27958`, lines 13318-13327: `DP_STREAM_MAPPER_CONTROL0` through `CONTROL3`. Base indexes are `3`.
- `dce_dc_hpo_hpo_dcperfmon_dc_perfmon_dispdec`, base `0x1a698`, lines 13330-13349: `DC_PERFMON23` counter control/state/value registers. Base indexes are `3`.
- `dce_dc_opp_abm0_dispdec` through `dce_dc_opp_abm3_dispdec`, bases `0x0`, `0x104`, `0x208`, `0x30c`, lines 13353-13846: four ABM instances with matching register layouts for backlight PWM levels, ABM control, ACE offsets/thresholds, histogram/luma statistics, sampling, histogram bins/results 1-24, and master lock. Base indexes are `3`.
- `dce_dc_hpo_hdmi_link_enc0_dispdec`, base `0x2656c`, lines 13849-13854: HDMI link encoder control and clock control. Base indexes are `3`.
- `dce_dc_hpo_hdmi_frl_enc0_dispdec`, base `0x26594`, lines 13857-13866: HDMI FRL config, buffer status, and memory control. Base indexes are `3`.
- `dce_dc_hpo_hdmi_stream_enc0_dispdec`, base `0x2634c`, lines 13869-13880: HDMI stream encoder clock, input mux, and clock-ramp FIFO status/control registers. Base indexes are `3`.
- `dce_dc_hpo_hdmi_tb_enc0_dispdec`, base `0x2637c`, lines 13883-13960: HDMI TMDS/transport block encoder control, pixel/packet/ACR/VBI/GC/generic packets, data island buffer, metadata, active/blanking, CRC, encryption, mode, FIFO status, and memory control registers. Base indexes are `3`.
- `dce_dc_mpc_mpcc_mcm0_dispdec` through `dce_dc_mpc_mpcc_mcm3_dispdec`, bases `0x0`, `0x240`, `0x480`, `0x6c0`, lines 13963-15088: four MPCC MCM instances with repeated color-management register layouts. Each includes shaper control/offset/scale/LUT index/data/write mask, shaper RAM A/B start/end/region registers, 3D LUT mode/index/data/read-write/output normalization/offsets, 1D LUT controls/data, 1D LUT RAM A/B curve parameters and regions, and memory power control. Base indexes are `3`.
- `dce_dc_dlpc_dlpc_dispdec`, base `0x0`, lines 15091-15108: DLPC enable, current count, OPTC snapshot, power-up, OTG resync, DCN ZSC/LONO power-up, spare, and counter-init registers. Base indexes are `2`.
- `dce_dpia_dpia_mu0_dpiadec`, base `0x72000`, lines 15111-15178: DPIA MU clock/reset controls for ports 0-3, TPI status/credits, interrupt control/status/ack, RBBMIF timeout/status, microsecond reference, port adapter status, glue control, perf-count controls/index/data, and spare. Base indexes are `3`.
- `dce_dc_hda_azcontroller_azdec`, base `0x0`, lines 15181-15222: HDA AZ controller CORB/RIRB pointers/control/status/size, immediate command/response, DMA position base, and wall-clock alias. Most base indexes are `0`; `regAZCONTROLLER1_WALL_CLOCK_COUNTER_ALIAS_BASE_IDX` is `1`.
- `dce_dc_hda_azendpoint_azdec` and `dce_dc_hda_azinputendpoint_azdec`, bases `0x0`, lines 15225-15238: HDA endpoint immediate command output/input interface data and index aliases. Base indexes are `0`.
- `dce_dc_dio_dio_dpia_mux0_dispdec` through mux3, bases `0x14de0`, `0x14de4`, `0x14de8`, `0x14dec`, lines 15241-15262: one `DIO_DPIA_MUX_CONTROL` register per mux. Base indexes are `2`.
- `dce_dc_dio_dig_stream_mapper_dispdec`, base `0x0`, lines 15265-15276: `DIG0_STREAM_MAPPER_CONTROL` through `DIG4_STREAM_MAPPER_CONTROL`. Base indexes are `2`.

## Control Flow

There is no runtime control flow in this chunk. The preprocessor simply exposes constants during compilation. Any behavioral sequencing is imposed by consumers elsewhere in the AMDGPU display driver, for example code that programs MPC color processing, ABM, HPO HDMI packet generation, DPIA MU, HDA audio, DIO muxing, or DIG stream mapping.

The only compile-time boundary visible here is the final `#endif`, which closes an include guard opened earlier in the file. This chunk does not show the guard name.

## State Model

The macros name MMIO register offsets and base-index selections. They do not hold mutable software state, but they map to mutable hardware state when used by register read/write helpers.

Important state domains represented here:

- MPC output composition state: mux selection, denormalization, CSC coefficient banks A/B, CRC/performance status, and vupdate lock sets.
- HPO HDMI/DP state: stream mapping, audio formatting, packet/metadata generation, FRL/link encoder configuration, CRC, encryption, FIFO, and memory-power controls.
- ABM state per OPP instance: PWM/backlight target/current/final levels, ACE parameters, luma/histogram statistics, update/sample rates, and lock controls.
- MPCC MCM state per MPCC instance: shaper LUTs, 3D LUTs, 1D LUTs, RAM A/B region definitions, per-channel offsets/scales, and MCM memory power.
- DLPC state: enable/count/snapshot/resync and power-up controls.
- DPIA MU state: port clocks/resets, adapter/TPI status, interrupts, timeouts, microsecond reference, and performance counters.
- HDA AZ audio state: CORB/RIRB command/response ring registers, immediate command interfaces, DMA position, wall-clock alias, and endpoint command data/index aliases.
- DIO/DIG routing state: DPIA mux control and DIG stream mapper controls.

## Dependencies

This header depends on consumers including it together with matching DCN 3.5 shift/mask headers or register-list tables. The constants by themselves do not define fields; field layout is resolved in companion files such as generated `*_sh_mask.h` headers or higher-level register descriptor tables.

The `_BASE_IDX` values are significant dependencies on the AMD register access framework. In this chunk, most DC/MPC/HPO/OPP/DPIA/MPCC symbols use base index `3`; DLPC and DIO/DIG stream mapper symbols use base index `2`; most AZ HDA controller/endpoint symbols use base index `0`; the AZ wall-clock alias uses base index `1`. Consumers must preserve the pairing of offset macro and base-index macro.

The repeated instance families imply array-like consumers elsewhere:

- ABM instances 0-3 have identical logical layouts at successive offset ranges.
- MPCC MCM instances 0-3 have identical logical layouts at larger strides.
- DIO DPIA mux instances 0-3 and DIG stream mapper instances 0-4 are likely indexed by link/engine selectors.

## Risks

- The chunk begins mid-address-block. Any per-block summary must merge with the previous chunk to recover the full `dce_dc_mpc_mpc_cfg_dispdec` block and the missing `regMPC_CRC_RESULT_GB` offset line.
- Register names are extremely repetitive. Manual edits or generated-diff review are prone to off-by-one instance errors, especially across ABM0-3 and MPCC_MCM0-3.
- Offset/base-index pairs must remain aligned. A wrong `_BASE_IDX` can point otherwise correct offsets at the wrong MMIO aperture.
- HDA AZ controller aliases intentionally share offsets: several CORB/RIRB and immediate command macros map to the same numeric offsets with different semantic names. Duplicate offsets are not automatically defects here.
- Some visible address-block comments have base address `0x0` while emitted offsets are nonzero. The comments and offsets should be interpreted through the generator/register-access scheme, not as standalone physical addresses.
- The final `#endif` appears in this chunk. Any automated splitter/merger must avoid treating later chunks as part of the same include guard because this is the end of the source file.

## Unresolved Cross-Chunk References

- The include guard opening and file-level comments are outside this range.
- The start of `dce_dc_mpc_mpc_cfg_dispdec` is outside this range, including `regMPC_CLOCK_CONTROL`, `regMPC_SOFT_RESET`, `regMPC_CRC_CTRL`, `regMPC_CRC_SEL_CONTROL`, `regMPC_CRC_RESULT_AR`, and the missing `regMPC_CRC_RESULT_GB` offset paired with line 13011.
- Companion field shift/mask definitions for all registers are outside this file chunk and are required to understand bit-level behavior.
- Runtime users that program these registers are outside this header. This chunk identifies hardware register API surface but cannot determine ordering, locking, or error handling in consumers.
