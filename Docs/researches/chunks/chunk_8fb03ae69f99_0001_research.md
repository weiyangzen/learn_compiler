# Chunk Research: chunk_8fb03ae69f99_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_offset.h`
Line range: 1-2666

## Scope

This chunk is the opening slice of a generated AMD DCN 3.0.0 register offset header. It starts with the SPDX tag and include guard, then defines preprocessor constants for DCN display register offsets and their `*_BASE_IDX` aperture selectors. It does not contain executable C, structs, enums, functions, or inline helpers.

The visible register blocks cover legacy VGA/display decode, DCCG clocks, DC/DMU power and interrupt plumbing, DMCU/DMCUB firmware interfaces, MMHUBBUB and DCHUBBUB memory hub registers, HDA/Azalia audio registers, VM context registers, and the first two HUBP instances through part of HUBP1 perfmon.

## APIs And Data Defined

- Header guard API: `_dcn_3_0_0_OFFSET_HEADER` is opened in this chunk but not closed here.
- Register macro API: each visible register is exported as `#define <name> <hex_offset>`, commonly paired with `#define <name>_BASE_IDX <index>`.
- Base index values in this chunk are primarily `1` for early VGA/DCCG display decode registers and `2` for most DMU, MMHUBBUB, HDA, DCHUBBUB, and HUBP registers. The early `mmVGA_MEM_WRITE_PAGE_ADDR`/`mmVGA_MEM_READ_PAGE_ADDR` macros use base index `0`.
- Address block comments provide the hardware grouping and local base address used by the generated register database. Representative visible blocks include:
  - `dce_dc_mmhubbub_vga_dispdec` for VGA page, render, sequencer, memory, DAC, and source selection registers.
  - `dce_dc_dccg_dccg_dispdec` and `dce_dc_dccg_dccg_dfs_dispdec` for pixel/ref/display clock control, DTOs, resync, gate disable, soft reset, VSYNC latch, audio DTO, and Dentist display clock control.
  - `dce_dc_dmu_*` blocks for display power gating domains, DMCU/DMCUB firmware memory windows, mailboxes, interrupts, timers, scratch registers, RBBMIF, and IHC display interrupt status.
  - `dce_dc_mmhubbub_*` blocks for MCIF writeback buffers, MMHUBBUB warmup, VGAIF, memory power, and perfmon registers.
  - `dce_dc_hda_*` blocks for Azalia stream index/data pairs, codec endpoints, controller registers, CRC, payload, memory power, and root codec parameters.
  - `dce_dc_dchubbub_*` blocks for SDPIF VM aperture registers, return-path DCC/CRC registers, hub arbitration/watermarks, VM contexts 0-15, and VM fault reporting.
  - `dce_dc_dcbubp0_*` and `dce_dc_dcbubp1_*` blocks for HUBP surface configuration, HUBPREQ surface addresses/pitch/flip/prefetch/timing, HUBPRET read-line state, cursor/DMDATA, and per-HUBP perfmon.
- Repeated indexed families are visible: `OTG0..5`, `DP_DTO0..5`, `DPPCLK0..5`, `DSCCLK0..5`, `SYMCLK[A-F]`, `DOMAIN0..11` and `DOMAIN16..21`, DMCUB scratch `0..15`, HDA streams `0..15`, output endpoints `0..7`, input endpoints `0..7`, VM contexts `0..15`, and HUBP/HUBPREQ/HUBPRET/CURSOR instances `0` and `1`.
- Several macros intentionally alias the same offset for different hardware access names, such as VGA indexed I/O aliases, `regHDMICHARCLK0_CLOCK_CNTL` and `mmHDMICHARCLK0_CLOCK_CNTL`, and `mmFMON_CTRL` and `mmFMON_CTRL_1`.

## Control Flow

There is no runtime control flow in this chunk. Its only compile-time behavior is normal C preprocessor substitution after consumers include the header.

Runtime access flow is implied by naming conventions rather than implemented here:

1. Driver code includes this header alongside matching mask/shift headers.
2. Register-access helpers in the AMDGPU/DC stack use an `mm*` macro as the register offset and the paired `*_BASE_IDX` macro to choose the MMIO aperture/base address.
3. Higher-level display code sequences reads/writes through those helpers to configure clocks, power gates, firmware mailboxes, memory hub behavior, audio, VM apertures, surface addresses, cursor state, flips, prefetch, and perf counters.

The sequencing constraints for those operations are outside this range; this header only supplies numeric addresses.

## State And Data Effects

- The chunk defines compile-time constants only. It allocates no storage and mutates no state by itself.
- Consumers use these constants to access hardware state. A wrong value can redirect an MMIO read/write to a different display register.
- State domains represented by the constants include:
  - Clock and timing state: DCCG DTOs, pixel rate controls, display/ref/symbol clock gates, VSYNC counters, and VTG controls.
  - Power and reset state: DMU display power-gating domains, memory power control/status registers, DCCG/DCHUBBUB/MMHUBBUB soft resets, and DMCUB low-power wake controls.
  - Firmware communication state: DMCU/DMCUB firmware start/end/ISR addresses, RAM access controls, inbox/outbox ring pointers, GPINT data, scratch registers, and interrupt enables/status.
  - Memory and VM state: framebuffer/AGP/HBM aperture registers, DCN VM context page table addresses, default/fault addresses, HUBPREQ surface/meta addresses, VMID settings, and MX L1 TLB controls.
  - Display fetch and composition state: HUBP surface/viewports, pitch, tiling, DCC return path config, prefetch, TTU/QoS, flip/vblank/nominal timing parameters, cursor position/surface/DMDATA, and arbitration watermarks.
  - Audio state: Azalia stream, endpoint, controller, DTO, CRC, payload, DMA, and codec parameter registers.

## Dependencies

- The file is part of the AMDGPU Linux DRM source tree under `drivers/gpu/drm/amd/include/asic_reg/dcn/`.
- Consumers depend on this header being synchronized with the corresponding DCN 3.0.0 mask/shift headers and generated register lists. This chunk only gives offsets and base indices, not bitfield layouts.
- Register access depends on AMDGPU/DC helper layers that understand `mm` offsets and `BASE_IDX` values. Those helpers are not visible in this header.
- Hardware meaning depends on AMD DCN 3.0 display IP. The comments expose generated address block names, but no register semantics beyond names are defined here.
- The chunk assumes preprocessor inclusion under C/C++ compilation. It has no standalone build target.

## Risks And Invariants

- This is generated hardware definition data. Manual edits are high risk because small numeric changes can silently misprogram hardware.
- Offset/base-index pairs must remain aligned. If an `mm*` macro is updated without the matching `*_BASE_IDX`, register helpers may access the right offset through the wrong aperture.
- Repeated instance blocks must preserve stride and naming consistency. HUBP0/HUBP1, HUBPREQ0/HUBPREQ1, cursor instances, HDA streams/endpoints, and VM contexts are mechanically patterned; a single shifted or missing macro can break per-instance table initializers in consuming code.
- Aliased offsets are intentional but fragile for de-duplication tools. For example, multiple VGA names share offsets, and both `regHDMICHARCLK0_CLOCK_CNTL` and `mmHDMICHARCLK0_CLOCK_CNTL` name `0x004a` with base index `2`.
- `mmVGA_MEM_WRITE_PAGE_ADDR` is defined twice at the top of the file with the same value before its base-index macro. Because the values match, it is not a conflicting redefinition, but linters or regeneration checks may still flag it.
- The chunk begins the include guard but does not contain the closing `#endif`; treating this slice as a standalone header would be syntactically incomplete.
- The line range ends in the middle of the `dce_dc_dcbubp1_dispdec_hubp_dcperfmon_dc_perfmon_dispdec` block. It includes `mmDC_PERFMON7_PERFMON_CNTL` but not that macro's `_BASE_IDX` or the rest of the perfmon register family.

## Unresolved Cross-Chunk References

- The rest of `dcn_3_0_0_offset.h` after line 2666 is needed for the closing include guard and all later DCN 3.0.0 register blocks.
- The trailing HUBP1 perfmon block continues in the next chunk with the missing `mmDC_PERFMON7_PERFMON_CNTL_BASE_IDX` and subsequent perfmon registers.
- Later chunks likely define additional HUBP instances and other display pipe blocks that should be checked for stride consistency with the HUBP0/HUBP1 patterns visible here.
- Matching mask/shift definitions for these offsets are outside this chunk and must be consulted to understand bitfields and valid values.
- The AMDGPU/DC register lists or structs that consume these macro names are outside this header; this chunk cannot confirm which visible macros are actively used.
- Hardware programming order, locking, polling, timeout handling, and error recovery are all implemented in driver source outside this macro-only range.
