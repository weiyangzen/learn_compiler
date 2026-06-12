# Chunk Research: chunk_6a1275b894a8_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`
Line range: 1-2629

## Scope

This chunk is the beginning of the generated DCN 3.2.0 register-offset header for AMD display hardware. It contains the AMD/MIT license, the opening include guard `_dcn_3_2_0_OFFSET_HEADER`, and a long sequence of preprocessor constants. There are no C functions, structs, enums, executable statements, or bitfield definitions in this range.

The visible data is organized by `// addressBlock:` comments. Each register normally has a pair of macros:

- `reg<NAME>`: register offset within an ASIC register segment.
- `reg<NAME>_BASE_IDX`: integer segment selector used by register access macros to add the correct DCN base segment.

Within lines 1-2629 there are 60 visible address blocks, 1183 register-offset macros, and 1182 complete `_BASE_IDX` companion macros. The missing companion is intentional for this chunk boundary: line 2629 defines `regCURSOR0_1_DMDATA_CNTL`, while `regCURSOR0_1_DMDATA_CNTL_BASE_IDX` is on line 2630 outside the requested range.

## APIs And Data Contract

The public API surface is macro-only. DCN 3.2 display code includes this header and expands register lists into numeric MMIO addresses by combining `reg...` with either a runtime or compile-time segment base. Common consumer patterns include:

```c
BASE(reg ## reg_name ## _BASE_IDX) + reg ## reg_name
BASE(reg ## block ## id ## _ ## reg_name ## _BASE_IDX) + reg ## block ## id ## _ ## reg_name
```

The macro names are the ABI between generated ASIC headers and hand-written display code. For example, clock, IRQ, GPIO, resource, DMUB, and GMC code include `dcn/dcn_3_2_0_offset.h` and expect names such as `regDENTIST_DISPCLK_CNTL`, `regDISP_INTERRUPT_STATUS`, `regDMCUB_REGION0_OFFSET`, `regDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A`, `regHUBP0_DCSURF_SURFACE_CONFIG`, `regHUBPREQ1_DCSURF_PRIMARY_SURFACE_ADDRESS`, and `regCURSOR0_1_CURSOR_CONTROL` to exist.

The chunk covers these register families:

- DCCG/display clocks: DISPCLK, DP/HDMI stream clocks, PHYPLL resync controls, DTO phase/modulo registers, GTC, SYMCLK, DPPCLK, audio DTO, VSYNC latch/counter, and DCCG gate/reset controls.
- DMU and DMCUB infrastructure: RBBMIF status/timeout, display interrupt status and destination routing, power-gating domains, SMU interrupt controls, DMCUB region/window/scratch registers.
- Writeback and color/writeback processing: DWB top control, frame-capture controls, CRC, output control, gamut remap, OGAM LUT and region tables.
- VGA and MCIF/MMHUBBUB paths: legacy VGA registers, MCIF writeback buffers/arbitration, MMHUBBUB latency/warmup controls.
- HDA/Azalia audio: controller/root registers, stream 0-15 index/data registers, codec endpoint and input endpoint index/data registers.
- DCHUBBUB: arbitration watermarks A-D, MALL, timeout/status/debug, SDPIF configuration/security, return-path CRC/compbuf, VM context/request/fault registers.
- HUBP/HUBPREQ/HUBPRET/cursor instances 0 and 1: surface configuration, addresses, viewports, VM/TLB controls, flip/vblank/nominal delivery parameters, TTU/QoS, memory power controls, read-line status, cursor surface/DMDATA registers.

## Control Flow

There is no runtime control flow inside the chunk. The only local preprocessor control is the include guard opened near the top of the file. Runtime behavior appears when other DCN 3.2 source files include this header and use its constants in register-list construction or direct MMIO helpers.

Typical consumer flow is:

1. Include `dcn_3_2_0_offset.h` with the matching `dcn_3_2_0_sh_mask.h`.
2. Define local helper macros such as `BASE`, `SR`, `SRI`, `REG`, or `REGI`.
3. Expand block/register lists into hardware register tables or accessors.
4. Use those computed addresses through display-manager register read/write helpers.

The `_BASE_IDX` values are part of that flow. Some consumers use runtime `ctx->dcn_reg_offsets[seg]`; others use generated compile-time constants such as `DCN_BASE__INST0_SEG<seg>`. A wrong base index changes the final MMIO address even if the visible offset value is correct.

## State And Semantics

This file contributes immutable compile-time state. It does not allocate runtime storage. The state is semantic hardware metadata: names, offsets, and base-segment selectors for a specific DCN 3.2.0 ASIC register map.

Several address blocks share local offsets but differ by base index or hardware decode path. The DCCG block, for instance, uses both base index `1` and `2` in the same logical address-block area; VGA also has aliases where multiple macro names map to the same offset. These aliases are meaningful because the consumers name registers by hardware function, not by unique numeric address alone.

The per-instance HUBP/HUBPREQ/HUBPRET/cursor blocks show the generated naming convention for display pipes. Instance 0 appears with base address `0x0`; instance 1 appears with base address `0x370`; the register names encode the instance number (`HUBP0`, `HUBPREQ1`, `CURSOR0_1`, etc.) and the offset values are already instance-adjusted in this header.

## Dependencies

Visible and inferred dependencies include:

- Matching bitfield/mask definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`.
- DCN 3.2 consumers such as `display/dc/resource/dcn32/dcn32_resource.c`, `display/dc/irq/dcn32/irq_service_dcn32.c`, `display/dc/gpio/dcn32/hw_factory_dcn32.c`, `display/dc/gpio/dcn32/hw_translate_dcn32.c`, `display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`, `display/dmub/src/dmub_dcn32.c`, and `amdgpu/gmc_v11_0.c`.
- Register-access helper macros in display code that concatenate macro tokens into `reg...` and `reg..._BASE_IDX` names.
- DCN base-segment definitions or runtime offset arrays used by `BASE(...)`.
- The generated register-map source that produced this header; it is not visible in this chunk.

## Risks And Edge Cases

- The chunk is generated macro data. Manual edits are high risk because compile-time token concatenation will fail loudly for missing names, but wrong numeric offsets or base indexes can compile and cause wrong MMIO accesses.
- The chunk ends in the middle of a register/base-index pair. A chunk-local parser should not assume every visible `reg...` macro has its companion inside this range.
- Offsets are not globally unique. Some aliases deliberately share the same numeric value, especially VGA-style indexed/data registers. De-duplicating by address would lose semantic names needed by consumers.
- Base indexes are as important as offsets. Changing `reg..._BASE_IDX` from `1` to `2`, or vice versa, can redirect an otherwise valid local offset into a different segment.
- Instance numbering is encoded into macro names and offsets. Copying an instance-0 definition into instance-1 code, or mixing `HUBP`, `HUBPREQ`, `HUBPRET`, and `CURSOR` prefixes, would produce register tables that address the wrong display pipe sub-block.
- This header must remain synchronized with `dcn_3_2_0_sh_mask.h`; offset-only changes without matching mask-field validation can lead to reads/writes using fields from a different register layout.

## Unresolved Cross-Chunk References

- The include guard closes later in the file, outside this chunk.
- `regCURSOR0_1_DMDATA_CNTL_BASE_IDX` is on line 2630, just after the requested range, and is needed to complete the final visible macro pair.
- The remainder of `dcn_dc_dcbubp1_dispdec_cursor0_dispdec` continues after line 2629 with DMDATA QoS/status/software data registers.
- Later chunks are needed for HUBP/HUBPREQ/HUBPRET/cursor instances beyond the partial instance-1 cursor block and for the rest of the DCN 3.2.0 register map.
- Full runtime meaning depends on the consuming DCN 3.2 register-list macros and hardware block implementations, which are outside this generated offset chunk.
