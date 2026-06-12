# Chunk Research: chunk_33d0f3c6c410_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_1_offset.h`
Line range: 1-2585

## Scope

This chunk is the opening slice of the DCN 2.0.1 ASIC register offset header. It contains the copyright/license block, the include guard start, and generated-style preprocessor macros mapping display hardware register names to MMIO register offsets and base-address segment indexes.

The visible content is declarative only. It defines 1,199 register offset macros and 1,199 matching `_BASE_IDX` macros. The chunk starts at the top of the file and ends inside the `dce_dc_dpp2_dispdec_dscl_dispdec` address block, so it is not a complete standalone header; the guard close and later DCN register blocks are outside this requested range.

## APIs And Data Defined

- Header guard:
  - `_dcn_2_0_1_OFFSET_HEADER` is introduced at lines 22-23.
- Register address macros:
  - Each hardware register is exported as `mm<REGISTER_NAME>` with a hexadecimal offset.
  - Each register has a paired `mm<REGISTER_NAME>_BASE_IDX` macro, whose value is the segment index passed through consumer-side `BASE(...)` macros.
- Address-block comments organize the data by generated IP block and base address. Blocks visible in this range include:
  - DCCG clocking and timing registers: `dce_dc_dccg_dccg_dispdec` and `dce_dc_dccg_dccg_dfs_dispdec`, including `DPPCLK_DTO_CTRL`, `DCCG_GATE_DISABLE_CNTL`, audio DTO, VSYNC latch/count, DISPCLK, DPPCLK, DSCCLK, GTC, and DTO control registers.
  - DMU/RBBMIF status and timeout registers.
  - HDA/Azalia display audio registers, including misc, endpoint, controller, root, and input endpoint blocks.
  - DCHUBBUB return path and hubbub arbitration, watermark, timer, clock, CRC, and debug registers.
  - Four HUBP instances, `HUBP0` through `HUBP3`, each with hubp, hubpreq, hubpret, and cursor register groups. These include surface config, viewport, pitch, address, meta-address, flip, TTU/QoS, prefetch, vblank/flip/nominal timing parameters, memory power, cursor, and DMDATA registers.
  - DPP instance groups for `DPP0`, `DPP1`, and the beginning of `DPP2`: DPP top, CNVC config, CNVC cursor, DSCL scaler, and color-management (`CM`) blocks for DPP0 and DPP1.
- Base-index distribution in this slice:
  - DCCG clock-generator macros use base index `1`.
  - Most display, audio, hubbub, HUBP, and DPP macros visible here use base index `2`.
- Instance pattern:
  - HUBP instance base comments advance by `0x370`: instance 0 at `0x0`, instance 1 at `0x370`, instance 2 at `0x6e0`, and instance 3 at `0xa50`.
  - DPP instance base comments advance by `0x5ac`: instance 0 at `0x0`, instance 1 at `0x5ac`, and instance 2 at `0xb58`.

## Control Flow

There is no executable control flow in this chunk. Runtime use is indirect through C preprocessor expansion in DCN 2.0.1 display code.

Consumers include this header and build register tables with macros such as:

- `SR(reg_name)`, which expands to `BASE(mm ## reg_name ## _BASE_IDX) + mm ## reg_name`.
- Indexed variants such as `SRI`, `SRII`, and related macros in `dcn201_resource.c` and `irq_service_dcn201.c`, which compose names like `mmHUBP0_DCSURF_SURFACE_CONFIG` or `mmDPP_TOP0_DPP_CONTROL`.

The resulting numeric addresses are then used by the display driver register helper layer for reads and writes during clock programming, resource construction, IRQ handling, hubbub/HUBP setup, DPP/scaler/color programming, cursor setup, flip handling, and audio setup. The actual branching, sequencing, register access, and synchronization logic live outside this header.

## State And Data Effects

- This chunk defines preprocessor constants only. It allocates no storage, mutates no state, and performs no MMIO by itself.
- At compile time, these macros determine the register addresses embedded in DCN 2.0.1 register tables.
- At runtime, those addresses affect hardware state only when used by downstream code that reads or writes registers. A wrong offset or base index in this header would redirect those accesses to the wrong MMIO address.
- The paired offset/base-index relationship is a key state invariant for consumers: offsets such as `mmDCCG_GATE_DISABLE_CNTL` are not complete physical addresses until combined with the appropriate `BASE(mmDCCG_GATE_DISABLE_CNTL_BASE_IDX)`.

## Dependencies

- Direct consumers found in this tree:
  - `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn201/dcn201_resource.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn201/dcn201_clk_mgr.c`
  - `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn201/irq_service_dcn201.c`
- These consumers include companion generated headers:
  - `dcn/dcn_2_0_1_sh_mask.h` for field shifts and masks.
  - `cyan_skillfish_ip_offset.h` for the segment-base macros used by `BASE(...)`.
  - Other IP-specific offset/mask headers such as DPCS, CLK, MMHUB, and NBIO headers.
- The macro names must align with register-list macros from DC display component headers, including DCCG, HUBP, DPP, audio, timing generator, IRQ, and resource construction lists. Missing or renamed macros would fail compilation where `SR(...)`-style macros paste the expected names.
- Register field programming depends on separate mask/shift definitions; this offset header only gives address locations, not bit layouts.

## Risks And Invariants

- Generated-header integrity is the main risk. The values are hardware ABI data for a specific ASIC revision; manual edits can silently send register reads/writes to unrelated hardware registers.
- Every visible register macro is expected to have a matching `_BASE_IDX` macro. In this chunk the count is balanced at 1,199 and 1,199; breaking this pairing would usually surface as compile errors in register-list expansion, but an incorrect base-index value could compile and still misaddress hardware.
- Instance spacing must stay consistent. HUBP and DPP blocks repeat with predictable base offsets and mostly identical register names with instance numbers substituted. A copied value from the wrong instance would be difficult to detect by type checking.
- The chunk cuts through the header mid-block. Lines after 2585 continue the `DPP2 DSCL` register group, including additional line-buffer, memory-power, and output-buffer registers. Treating this slice as a complete file would lose required macros and the final `#endif`.
- Some generated address comments show per-block base addresses, while the actual macros hold flattened offsets plus a base index. Consumers rely on the generated offset scheme, not just the comments.
- The DPP2 top block in this slice has fewer visible top-register macros than DPP0/DPP1 because the generated contents differ at this point; this should not be normalized manually without checking the ASIC source data and downstream register lists.

## Unresolved Cross-Chunk References

- The remainder of `dcn_2_0_1_offset.h` after line 2585 continues DPP2 and later display blocks, and contains the include guard close.
- Companion field definitions in `dcn_2_0_1_sh_mask.h` are outside this chunk and are required to understand the bit-level meaning of each register.
- Segment-base definitions in `cyan_skillfish_ip_offset.h` are outside this chunk and are required to resolve `_BASE_IDX` values to final MMIO addresses.
- The register-list macros that consume these names are scattered across DCN 2.0.1 resource, clock, IRQ, DCCG, HUBP, DPP, audio, and helper headers; this chunk only exposes the pasted macro names and values.
- Hardware sequencing constraints, locking, timing, power-state rules, and register read/write side effects are not present here; they must be researched in the consumer implementation chunks.
