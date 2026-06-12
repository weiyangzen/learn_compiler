# Chunk Research: chunk_9884e8348fbc_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`
Line range: 12955-15507

## Scope

This chunk is a generated-style AMD DCN 3.0.0 register offset header segment. It contains C preprocessor constants only: `mm...` memory-mapped register offset macros and their paired `..._BASE_IDX` macros. There are no functions, structs, enums, storage definitions, or executable statements in the range.

The range starts inside the `DSCC1` Display Stream Compression Controller block, continues through DSC instances 2-5, writeback 0, MPC MPCC/OGAM instances 0-5, MPC global config/output CSC blocks, and ends inside the MPC RMU shaper block.

## APIs And Data Defined

- The chunk defines 2,414 macros: 1,207 register offset constants and 1,207 companion `..._BASE_IDX` constants.
- Visible base-index values split by register island: DSC and DWB registers use `_BASE_IDX 2`, while MPC/MPCC/RMU registers use `_BASE_IDX 3`.
- The first visible macros complete the tail of the `mmDSCC1_DSCC_*` block: PPS config registers 14-22, memory power control, squared-error accumulators, max absolute error registers, rate-buffer fullness counters, rate-control-buffer fullness counters, and test debug index/data registers.
- DSC instance blocks 2-5 define repeated per-instance surfaces:
  - `mmDSC_TOP{2..5}_DSC_TOP_CONTROL` and `DSC_DEBUG_CONTROL`.
  - `mmDSCCIF{2..5}_DSCCIF_CONFIG0/1`.
  - `mmDSCC{2..5}_DSCC_CONFIG0/1`, status, interrupt control/status, PPS config 0-22, memory power, error counters, fullness counters, and debug index/data registers.
  - `mmDC_PERFMON23` through `mmDC_PERFMON26` counters for DSC2 through DSC5.
- The DSC1 perfmon tail is represented by `mmDC_PERFMON22_*` after the chunk-start DSCC1 tail.
- Writeback 0 defines `mmDWB_*` and `mmFC_*` controls for DWB clock/memory, flow-control windowing, update, CRC, output, MMHUBBUB backpressure, host-read, overflow, and soft reset.
- Writeback 0 color-processing registers define HDR multiply, gamut remap matrix A/B coefficients, output gamma control/LUT access, and RAMA/RAMB piecewise region controls through region 32-33. Its perfmon surface is `mmDC_PERFMON27_*`.
- MPCC instances 0-5 define repeated top-level composition registers: top selection, BOT selection, opp/id-lut selection, control, status, alpha multiplier, background color, pre-multiplied alpha, and SM control.
- MPCC OGAM instances 0-5 define repeated output-gamma and gamut-remap surfaces: OGAM control/LUT access, RAMA/RAMB start/slope/base/end/offset/region controls, gamut remap coefficient format/mode, and A/B gamut-remap matrices.
- MPC config defines global clock, soft reset, CRC control/results, perfmon event control, bypass background, host read, DPP/pending status, per-plane vupdate lock sets 0-5, and `mmMPC_DWB0_MUX`.
- MPC output CSC defines output mux and denorm controls for outputs 0-5, shared CSC coefficient format, and per-output CSC mode and A/B matrix coefficients for outputs 0-5.
- The final visible RMU block defines global RMU control/memory power and the start of `mmMPC_RMU0_SHAPER_*`: shaper control, offsets, scales, LUT access, write-enable mask, RAMA start/end controls, and RAMA region entries through `REGION_10_11`.

## Control Flow

There is no direct control flow in this chunk. All content is compile-time register-address data consumed by AMDGPU display code through macros that paste register names and compute addresses from `BASE_IDX` plus offset.

Runtime control flow reaches these constants indirectly when DCN 3.0 display code configures DSC compression, writeback capture, MPC composition, MPCC output gamma/gamut remapping, output CSC, RMU shaper state, performance counters, CRCs, soft resets, and related power/clock controls. The sequencing, validation, polling, and interrupt handling logic lives in consuming driver modules, not in this header.

## State And Data Effects

- The header segment allocates no runtime storage and mutates no state by itself.
- The constants are state-critical indirectly: incorrect offsets or base indices can route MMIO reads/writes to the wrong DCN hardware block.
- `_BASE_IDX 2` appears on DSC/DWB/perfmon display-decode blocks in this range; `_BASE_IDX 3` appears on MPC/MPCC/RMU blocks. Consumers rely on this split when translating offsets to SOC register addresses.
- Instance symmetry is a major data invariant. DSC2-5, MPCC0-5, MPCC_OGAM0-5, and MPC_OUT0-5 are laid out as parallel macro families, and consumer code may assume those families can be selected mechanically by instance number.
- LUT/index/data register pairs expose indirect stateful programming surfaces. For OGAM, DWB OGAM, and RMU shaper programming, consumers must drive index/data/control registers in the required hardware order.
- Perfmon registers expose counter state but do not define event IDs or sampling policy in this chunk.

## Dependencies

- This file depends on the surrounding include guard and the rest of `dcn_3_0_0_offset.h` for adjacent address blocks not fully visible here.
- Field-level meaning depends on the matching DCN 3.0.0 shift/mask header, normally `dcn_3_0_0_sh_mask.h`; this offset header provides addresses only.
- Address computation depends on AMDGPU/DC register helper macros such as register-list initializers and `BASE(...)`/`SR(...)`-style accessors outside this chunk.
- Hardware base-address segment tables outside this file interpret `_BASE_IDX 2` and `_BASE_IDX 3`.
- Functional dependencies are spread across AMD display subsystems: DSC encoder/control code, writeback code, MPC/MPCC programming, color pipeline/gamma/gamut code, CRC/perfmon helpers, and power/reset paths.
- The numeric values are implicitly generated from an ASIC register database. Manual edits require synchronization with the generator or hardware specification.

## Risks And Invariants

- The chunk begins in the middle of a DSCC1 block. The `mmDSCC1_DSCC_PPS_CONFIG14` offset itself is immediately before the requested range, while its `_BASE_IDX` macro is the first visible line. A per-file merge must join this with the previous chunk before treating the DSCC1 block as complete.
- The chunk ends in the middle of the RMU shaper block. Later `mmMPC_RMU0_SHAPER_RAMA_*`, RAMB, and any additional RMU shaper registers are outside this range.
- Offset/base-index pairs must remain paired exactly. Generated register accessors often refer to both names mechanically, so a missing `_BASE_IDX` or wrong base index can cause compile failures or misaddressed MMIO.
- Repeated instance families must remain symmetrical unless the hardware spec explicitly differs. Editing only one of DSC2-5, MPCC0-5, MPCC_OGAM0-5, or MPC_OUT0-5 risks breaking a single pipe or output while other instances continue to work.
- Apparent gaps are hardware-defined. For example, perfmon blocks and MPC config ranges are not purely dense after every register; consumers should not infer missing registers by filling gaps.
- This header does not encode access semantics such as read-only, write-one-to-clear, polling requirements, double-buffering, or lock/update ordering. Those rules must come from masks/specs and consuming code.

## Unresolved Cross-Chunk References

- The earlier part of `dce_dc_dsc1_dispdec_dscc_dispdec`, including the block comment and `mmDSCC1_DSCC_PPS_CONFIG14`, is before line 12955.
- The remainder of `dce_dc_mpc_mpc_rmu_dispdec` is after line 15507.
- Field masks, shifts, and bit definitions for all registers are outside this chunk.
- Register consumers that map these macros into structs, register lists, and hardware programming sequences are outside this chunk.
- The exact generated-source metadata and ASIC database used to produce these offsets is not visible in this source slice.
