## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`

Partial view of a generated AMD DCN 3.2.1 register-offset header. This chunk contains only preprocessor constants mapping hardware register/index names to numeric offsets and base-index selectors. There is no executable logic, data structure definition, or inline helper code visible.

Purpose: expose symbolic names for MMIO/register-table access in AMDGPU display code. The visible registers cover HPO DisplayPort link/symbol encoder blocks, DP DPHY SYM32 blocks, HD Audio/Azalia controller and endpoints, legacy VGA indexed registers, audio descriptor/sink-info indices, CRC result indices, stream latency/FIFO counters, and repeated Azalia F0 endpoint/input-endpoint register sets.

Important symbols/configuration:
- `regDP_SYM32_ENC3_*`: DP SYM32 encoder instance 3 registers for video FIFO, MSA, pixel format, SDP/GSP packets, audio SDP, CRC, stream control, panel replay, memory power, and spare registers. Most use `_BASE_IDX 2`.
- `regDP_LINK_ENC0_*`, `regDP_LINK_ENC1_*`: HPO DP link encoder clock/spare registers.
- `regDP_DPHY_SYM320_*`, `regDP_DPHY_SYM321_*`: DPHY SYM32 control/status, VC rate/SAT state, test-pattern, PRBS seed, custom pattern, error, symbol override, and CRC registers.
- `regCORB_*`, `regRIRB_*`, `regIMMEDIATE_*`, `regDMA_POSITION_*`: Azalia/HDA controller command/response ring and DMA position registers.
- `regAZSTREAM0_*` through `regAZSTREAM7_*`: output stream descriptor control, buffer, format, BDL pointer, and LPIB alias offsets.
- `ixSEQ*`, `ixCRT*`, `ixGRA*`, `ixATTR*`: legacy VGA sequencer, CRT controller, graphics, and attribute indexed-register constants.
- `ixAZALIA_F2_*`, `ixAZF0*`: indexed Azalia codec, endpoint, stream, CRC, descriptor, sink-info, and input endpoint constants.
- Repeated endpoint blocks `ixAZF0ENDPOINT0_*` through `ixAZF0ENDPOINT7_*` share identical local offsets, suggesting per-endpoint indexed register windows.
- Repeated input endpoint blocks `ixAZF0INPUTENDPOINT0_*` through `ixAZF0INPUTENDPOINT7_*` likewise share identical local offsets.

Dependencies/integration role: consumers likely include this header to build ASIC-specific register tables or to pass symbolic register offsets into AMDGPU register read/write macros. The paired `_BASE_IDX` constants indicate which register base aperture/table should be used for address resolution. The `reg*` constants are direct register offsets; the `ix*` constants are indexed-register addresses.

Risks:
- Any incorrect constant silently targets the wrong hardware register, which can break display link training, audio, CRC diagnostics, power control, or legacy VGA behavior.
- Duplicate numeric offsets are intentional in some blocks, e.g. multiple views of packed HDA registers at the same offset, so automated duplicate detection must account for aliases.
- The repeated endpoint/register-window patterns are easy to edit inconsistently by hand; this file should be treated as generated or spec-derived.
- This chunk begins mid-file and ends at `#endif`; include guards, generation metadata, and earlier register ranges are not visible here.

Study notes:
- Read names by hierarchy: `regDP_DPHY_SYM321_DP_DPHY_SYM32_CRC_STATUS` means register-space symbol for DPHY SYM32 instance 1 CRC status.
- `reg..._BASE_IDX` values are as important as offsets for address calculation.
- `ix...` names represent indexed register offsets rather than ordinary `reg...` MMIO-style symbols.
- The Azalia/HDA section mirrors common audio hardware concepts: CORB/RIRB command rings, stream descriptors, BDL pointers, LPIB snapshots, codec converter controls, pin controls, audio descriptors, channel allocation, and sink info.
