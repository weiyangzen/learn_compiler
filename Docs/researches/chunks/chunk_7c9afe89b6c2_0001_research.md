# Chunk Research: chunk_7c9afe89b6c2_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`
Line range: 1-2653

## Scope and Role

This chunk is the opening 2653 lines of the AMD DCN 3.1.5 ASIC register offset header. It is generated-style hardware map data, not executable driver logic. The visible API surface is a large set of preprocessor constants named `reg*_BASE_IDX` and `reg*`, where each register has an offset value and a companion base-index selector used by AMDGPU display register access macros.

The range starts with the MIT license header and include guard `_dcn_3_1_5_OFFSET_HEADER`, then defines offsets for early DC display blocks: DCCG clock generation, DMU/DMCU/DMCUB control, display writeback, MMHUBBUB/VGA/memory-client paths, HDA/Azalia audio, DCHUBBUB arbitration/VM/return path, and the beginning of HUBP instance 0 and instance 1. The chunk ends mid-block inside `dce_dc_dcbubp1_dispdec_hubpreq_dispdec`, immediately after `regHUBPREQ1_DCSURF_FLIP_CONTROL2_BASE_IDX`; subsequent `HUBPREQ1` registers continue at line 2654.

## Visible APIs and Data Surface

- Include guard: `_dcn_3_1_5_OFFSET_HEADER`.
- Register offset macros: each `#define regNAME 0xNNNN` exposes the register's address offset within the address space selected by its companion base index.
- Base-index macros: each `#define regNAME_BASE_IDX N` identifies the register base table slot. Visible values are mostly `2`, with important early DCCG entries at `1`, and a few VGA memory page registers at `0`.
- Address-block comments document hardware grouping and base-address metadata. They are comments only, but they are useful for generated-table audits and for mapping macros back to IP blocks.
- The visible chunk contains repeated per-instance families. Examples include `DC_PERFMON0` through `DC_PERFMON7`, `AZF0STREAM0` through `AZF0STREAM15`, `AZF0ENDPOINT0` through `AZF0ENDPOINT7`, `AZF0INPUTENDPOINT0` through `AZF0INPUTENDPOINT7`, and the start of replicated `HUBP0`/`HUBP1` families.

Major address-block families visible in this chunk:

- `dce_dc_dccg_*`: display clock-generation controls, DTOs, pixel-rate controls, resync controls, clock gating, soft reset, audio DTO, and DCCG perfmon blocks.
- `dce_dc_dmu_*`: DMCU firmware/RAM/interrupt/mailbox registers, RBBMIF timeout/status, DMU interrupt destinations, misc clock/power registers, domain power-gating state, and DMCUB memory-region, mailbox, interrupt, scratch, timer, wake, and security controls.
- `dce_dc_wb0_*`: display writeback top-level controls, flow control, CRC, overflow/soft reset/debug, writeback color-processing/gamut-remap/output gamma LUT state, and writeback perfmon registers.
- `dce_dc_mmhubbub_*`: legacy VGA/VGAIF, MCIF writeback buffers, warmup, watermark, memory power, clock/reset, and MMHUBBUB perfmon state.
- `dce_dc_hda_*`: Azalia controller, codec root, misc clock, perfmon, stream index/data pairs, endpoint index/data pairs, and input endpoint index/data pairs.
- `dce_dc_dchubbubl_*`: DCHUBBUB arbitration watermarks, self-refresh and DRAM clock-change watermarks A-D, host VM, timeout, global timer, surface checks, VTG controls, SDPIF address aperture/security/power state, return-path DCC/CRC/DET/compbuf state, VM request contexts 0-15, and DCHUBBUB perfmon.
- `dce_dc_dcbubp0_*` and beginning of `dce_dc_dcbubp1_*`: HUBP surface configuration, viewport dimensions, request sizing, clock/debug windows, HUBPREQ surface addresses and meta addresses, VM/TTU/prefetch/blank/flip/nominal timing, HUBPRET read-line controls, cursor/DMDATA state, and HUBP perfmon.

## Control Flow

There is no runtime control flow in this chunk. The compiler sees a sequence of macro definitions guarded by a single include guard. Operationally, the flow is external:

1. DCN 3.1.5 display code includes this offset header, usually along with the matching shift/mask header.
2. Register-list macros or typed register tables refer to `reg...` names and `reg..._BASE_IDX` names.
3. AMDGPU register-access helpers combine the base-index table, offset macro, instance mapping, and bitfield masks to read or write MMIO registers.

The ordering inside the file follows hardware address blocks and repeated instance families. That order matters for maintainability and generated diffs, but not for C control flow.

## State and Invariants

- The file carries hardware address state as preprocessor constants. It owns no C storage and creates no symbols by itself.
- Each register offset should be paired with exactly one `_BASE_IDX` macro in the same visible family. Consumers commonly assume both names exist.
- Repeated blocks preserve consistent suffix structure. For example, each visible `DC_PERFMONn` block exposes the same counter/control/value register pattern; each visible Azalia stream or endpoint exposes an index/data pair.
- Base-index values are part of the address contract. Changing an offset without changing the base index, or vice versa, can redirect MMIO operations to the wrong hardware block.
- Some visible macros intentionally alias the same numeric offset, especially VGA legacy register names such as `CRTC8_IDX`/`CRTC8_DATA`, `ATTR*`, `GEN*`, `SEQ8_*`, `DAC_*`, and `GRPH8_*`. These represent legacy indexed I/O semantics and should not be deduplicated mechanically.
- The chunk is incomplete relative to the full 15195-line header. Whole-file conclusions about all DCN 3.1.5 blocks require later chunks.

## Dependencies

- Primary consumers are AMDGPU display driver sources under `drivers/gpu/drm/amd/display`, especially DCN 3.1.5 register tables that include `asic_reg/dcn/dcn_3_1_5_offset.h`.
- The sibling header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h` likely supplies field shift and mask macros for the same register names. This chunk only supplies offsets and base indexes.
- Register access depends on AMDGPU/DC register helper macros that interpret `regNAME` and `regNAME_BASE_IDX`; those helpers are outside this header.
- Correctness depends on the ASIC register specification or generated source used to create this header. The comments name the hardware address blocks but do not validate offsets.
- The include guard prevents duplicate macro definition within one translation unit, but this header still must be coordinated with other DCN version headers to avoid accidentally mixing register maps for different ASICs.

## Risks and Edge Cases

- Manual edits are high risk because these constants directly drive MMIO addresses. A one-hex-digit offset error can silently program the wrong display register.
- The file is too regular for normal code review to catch many mistakes. Validation usually needs generated-source comparison, hardware documentation, or runtime register smoke tests.
- Numeric aliases are not necessarily bugs. Legacy VGA and indexed register windows can expose several semantic names at the same offset.
- Repeated instance families are easy to misalign. `HUBP0` and `HUBP1` visible offsets follow similar structure but with different bases; copying one instance to another without generated backing can create a consistent-looking but wrong map.
- The boundary at line 2653 splits `HUBPREQ1`. A report or tool that treats this chunk as a complete block will miss later `HUBPREQ1` in-use, earliest-in-use, TTU, VM, timing, memory-power, and related registers beginning after the chunk.
- Because the visible file is a header of macros, consumers can compile even when a macro value is wrong. Most errors become runtime display, power, audio, VM fault, or hang symptoms rather than compile-time failures.

## Unresolved Cross-Chunk References

- Lines after 2653 continue the `dce_dc_dcbubp1_dispdec_hubpreq_dispdec` address block, starting with `regHUBPREQ1_DCSURF_SURFACE_FLIP_INTERRUPT`.
- Later chunks are needed for the rest of HUBP1, additional HUBP/cursor/perfmon instances, OPP/OPTC/DSC/DPP/MPC and other display engine blocks, and the closing `#endif` for the include guard.
- Whole-file pairing checks between every `reg...` macro and every `_BASE_IDX` macro require all chunks.
- Whole-file DCN 3.1.5 integration requires correlating this offset header with the matching shift/mask header and the display driver register-list initializers that consume these macros.
