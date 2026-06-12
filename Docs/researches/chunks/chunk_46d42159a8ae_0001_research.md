# Chunk Research: chunk_46d42159a8ae_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_1_offset.h`
Line range: 1-2628

## Overview

This chunk is the opening slice of a generated AMD DCN 3.2.1 register-offset header. It contains copyright/license text, the start of the include guard `_dcn_3_2_1_OFFSET_HEADER`, and register address macro definitions grouped by `// addressBlock:` comments. It exposes compile-time constants only; there are no functions, structs, enums, inline helpers, conditionals beyond the include guard, or executable statements in this range.

The local macro API pattern is:

- `reg<REGISTER_NAME>`: register offset within the associated display register aperture/base index.
- `reg<REGISTER_NAME>_BASE_IDX`: numeric base index used by AMD register access macros to choose the MMIO aperture/address base.

Within this chunk there are 2366 `#define` lines: the include guard define, 1183 non-`_BASE_IDX` definitions, and 1182 `_BASE_IDX` definitions. The count is intentionally uneven because line 2628 starts `regCURSOR0_1_DMDATA_CNTL` and its paired `_BASE_IDX` line is outside this chunk.

## Address Blocks Covered

The chunk covers these register groups:

- DCCG/display clock generation: `dce_dc_dccg_dccg_dfs_dispdec` and `dce_dc_dccg_dccg_dispdec`, including `DENTIST_DISPCLK_CNTL`, PHY PLL pixel resync controls, DP/HDMI/DTB/DSC/DPP DTO parameters, clock gate controls, audio DTOs, vsync latches, soft reset, and symbol-clock controls.
- DMU infrastructure: `dce_dc_dmu_rbbmif_dispdec`, `dce_dc_dmu_ihc_dispdec`, `dce_dc_dmu_dmu_misc_dispdec`, `dce_dc_dmu_dc_pg_dispdec`, and `dce_dc_dmu_dmcub_dispdec`, including timeout/status, interrupt status/destination routing, power-gating domains, DMCUB region/address/top registers, inbox/outbox queues, scratch registers, GPINT, timer, memory/security, and fault registers.
- Display writeback: `dce_dc_wb0_dispdec_dwb_top_dispdec` and `dce_dc_wb0_dispdec_dwbcp_dispdec`, including DWB scaler/format, frame capture, CRC, output/overflow, gamut remap, HDR multiplier, OGAM LUT, and RAM A/B piecewise-gamma region registers.
- Legacy VGA/MMHUBBUB and MCIF writeback: `dce_dc_mmhubbub_vga_dispdec`, `dce_dc_mmhubbub_vgaif_dispdec`, `dce_dc_mmhubbub_mcif_wb0_dispdec`, and `dce_dc_mmhubbub_mmhubbub_dispdec`, including VGA page/control/index/data aliases, MCIF controls, WB buffer manager/status/address/watermark/arbitration registers, and MMHUBBUB clock/status registers.
- HDA/Azalia display audio: `dce_dc_hda_azf0controller_dispdec`, `dce_dc_hda_azf0root_dispdec`, `dce_dc_hda_az_misc_dispdec`, stream blocks `azf0stream0` through `azf0stream15`, endpoint blocks `azf0endpoint0` through `azf0endpoint7`, and input endpoint blocks `azf0inputendpoint0` through `azf0inputendpoint7`.
- HUBBUB memory hub: `dce_dc_dchubbubl_hubbub_dispdec`, `dce_dc_dchubbubl_hubbub_sdpif_dispdec`, `dce_dc_dchubbubl_hubbub_ret_path_dispdec`, and `dce_dc_dchubbubl_hubbub_vmrq_if_dispdec`, including arbitration/watermark sets A-D, MALL controls, timeout/status, performance counters, VM context 0-15 page table registers, fault registers, and SDP/return-path/VMRQ registers.
- HUBP pipe instances 0 and 1, partially: `dce_dc_dcbubp0_dispdec_hubp_dispdec`, `hubpreq`, `hubpret`, `cursor0`, then `dce_dc_dcbubp1_dispdec_hubp_dispdec`, `hubpreq`, `hubpret`, and the start of `cursor0`.

## Control Flow

There is no runtime control flow. Preprocessor flow is limited to:

- `#ifndef _dcn_3_2_1_OFFSET_HEADER`
- `#define _dcn_3_2_1_OFFSET_HEADER`

The corresponding `#endif` is outside this chunk because the full header continues past line 2628. Any source file including this header receives a flat namespace of preprocessor constants.

## State and Data Model

The file models hardware register state indirectly through immutable numeric offsets. It does not store runtime state, but downstream driver code will use these macros to read/write mutable GPU display hardware state through MMIO/register accessor helpers.

Important state families represented in this chunk include:

- Clock and reset state: DCCG, DPPCLK, DSCCLK, DTBCLK, DP/HDMI stream clocks, symbol clocks, audio DTOs, and soft reset registers.
- Interrupt state: DMU/IHC status continuations, interrupt destination registers, DMCUB interrupt enable/ack/status/type, HDA/Azalia stream/endpoint interrupt/status-related registers, DCHUBBUB timeout interrupts, and HUBPRET/CURSOR interrupt registers.
- Power state: DC power-gating domains, DMU deep-sleep allow controls, DMCUB memory power controls, Azalia memory power controls, HUBP/HUBPREQ/HUBPRET/CURSOR memory power controls.
- Memory/addressing state: DMCUB memory regions, inbox/outbox queue pointers, MCIF writeback buffers, HUBBUB VM contexts, HUBP surface/meta/cursor addresses, system aperture, TLB, page tables, and fault addresses.
- Timing/QoS state: DCCG DTOs, GPU timer start/read controls, DCHUBBUB watermarks, HUBPREQ prefetch/nominal/flip/vblank parameters, and per-line delivery settings.
- Color/writeback state: DWB format/scaler/CRC/output, gamut remap coefficients, HDR multiplier, OGAM LUT and RAM region controls.

## Dependencies

This header has no `#include` directives in the chunk. Its dependencies are implicit:

- It depends on the AMD ASIC register-generation convention that emits `reg*` offset macros paired with `reg*_BASE_IDX` macros.
- It is normally consumed by AMDGPU/DC register-list headers and source files that combine these names with field-mask/shift headers and register access helpers.
- Correct interpretation depends on companion headers for bit fields and masks, likely sibling files for DCN 3.2.1 register masks/shifts.
- Correct MMIO behavior depends on downstream code using the matching base index and register offset together; the offset alone is not a complete physical address.

## Risks and Edge Cases

- Macro namespace collision risk is high by design: all constants are global preprocessor names. Include guards only prevent repeated inclusion of this file, not collisions with other generated ASIC headers.
- Some symbolic names intentionally share offsets in legacy indexed VGA space, such as CRTC/SEQ/ATTR/DAC alias registers. Consumers must know whether the register is direct, indexed, read-only alias, or write-only alias.
- Repeated register families are easy to mis-index manually. Examples include stream0-15, endpoint0-7, inputendpoint0-7, VM_CONTEXT0-15, HUBP/HUBPREQ instance 0/1, and watermark sets A-D.
- The chunk includes base indices `0`, `1`, and `2`. Using the wrong `_BASE_IDX` with a valid offset can target the wrong aperture.
- Generated offsets are hardware-contract data. Manual edits are risky because errors compile cleanly but can produce invalid MMIO access, broken display clocking, bad memory programming, or missed interrupts.
- The chunk boundary splits a macro pair at line 2628: `regCURSOR0_1_DMDATA_CNTL` is visible without its `_BASE_IDX` companion inside this range.

## Unresolved Cross-Chunk References

- The include guard is opened in this chunk but closes later in the file.
- `regCURSOR0_1_DMDATA_CNTL` at line 2628 continues into the next chunk, where its `_BASE_IDX` definition and remaining cursor/HUBP1 registers should appear.
- HUBP pipe coverage is partial. Instance 0 is covered through cursor DMDATA registers, instance 1 is only covered through the start of cursor0, and later HUBP instances are outside this range.
- Companion bitfield definitions, mask/shift macros, and accessor tables are not present in this offset header chunk and must be researched in related generated headers or consuming DCN source files.
