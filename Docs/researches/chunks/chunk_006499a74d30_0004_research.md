# Chunk Research: chunk_006499a74d30_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 7457-9974

## Overview

This chunk is a generated DCN 3.6.0 ASIC register shift/mask header fragment. It contains only preprocessor constants and address-block comments; there are no functions, types, includes, or conditional compilation blocks in the visible range.

The visible range starts inside the `DCHUBBUB_SDPIF_CFG0` field list and ends inside `HUBPREQ1_DCN_VM_MX_L1_TLB_CNTL`, so both boundaries depend on adjacent chunks for complete register definitions. Within the range, the file maps hardware register fields to `__SHIFT` bit positions and `__MASK` bit masks for DCHUBBUB, DCN VM, DC perfmon, HUBP/HUBPREQ pipe 0 and pipe 1, HUBPRET0, and CURSOR0 register blocks.

## APIs

The exported interface is the macro namespace consumed by AMD display register helpers:

- Each hardware field is represented as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Values are integer constants, mostly 32-bit masks with an `L` suffix and hexadecimal shift positions.
- Address-block comments group the macros by generated hardware block, for example `dce_dc_dchubbubl_hubbub_ret_path_dispdec`, `dce_dc_dchubbubl_hubbub_vmrq_if_dispdec`, `dce_dc_dcbubp0_dispdec_hubp_dispdec`, and corresponding `hubpreq`, `hubpret`, `cursor0`, and perfmon blocks.

Main API surfaces visible in this chunk:

- `DCHUBBUB_SDPIF_*`, `DCHUBBUB_FORCE_IO_STATUS_*`, `DCN_VM_FB_*`, `DCN_VM_AGP_*`, `DCN_VM_LOCAL_HBM_*`, and `DCHUBBUB_SDPIF_PIPE_*` expose SDPIF credit/status, host VM security level, framebuffer/AGP aperture, local HBM range, pipe security/noalloc, and SDPIF memory power fields.
- `DCHUBBUB_RET_PATH_*`, `DCHUBBUB_CRC*`, `DCHUBBUB_DCC_STAT*`, `DCHUBBUB_COMPBUF_CTRL`, `DCHUBBUB_DET[0-3]_CTRL`, `DCHUBBUB_MEM_PWR_*`, `COMPBUF_MEM_PWR_*`, `COMPBUF_RESERVED_SPACE`, and `DCHUBBUB_DEBUG_CTRL_0` expose return-path memory power, CRC capture, DCC statistics, compbuf/DET sizing, memory power gating, reserved compbuf partitions, and debug state.
- `DCN_VM_CONTEXT[0-15]_*`, `DCN_VM_DEFAULT_ADDR_*`, `DCN_VM_FAULT_*`, and `DCN_VM_FAULT_ADDR_*` expose VM context page-table control/base/start/end, default fault address, fault control, fault status, and fault address fields.
- `DC_PERFMON6_*` and `DC_PERFMON7_*` expose performance counter control, counter state, perfmon control, and value registers.
- `HUBP0_*` and `HUBP1_*` expose surface pixel format, tiling, viewport, request size, hubp control, clock control, VM page config, MALL config/status, debug, and clock measurement fields for two hubp instances.
- `HUBPREQ0_*` and `HUBPREQ1_*` expose surface pitch, VMID, primary/secondary and metadata surface addresses, DCC/TMZ surface control, flip control/interrupt/inuse state, TTU/QoS, system aperture, L1 TLB control, blanking/timing, prefetch, vblank/flip/nominal delivery parameters, cursor settings, UCLK p-state force, request memory power, and status fields. The `HUBPREQ1` section is incomplete in this chunk.
- `HUBPRET0_*` exposes return/read-line control, memory power, interrupt, value, and status fields.
- `CURSOR0_0_*` exposes cursor enable/mode/pitch/size/position/hot spot, cursor surface address, stereo control, destination offset, memory power, DMDATA address/control/QoS/status/software access fields.

No callable C API is implemented here. Consumers typically use these constants through register macros such as `FD_MASK`, `FD_SHIFT`, `REG_SET`, `REG_UPDATE`, `REG_GET`, and generated `*_SF(...)` field-list macros in display code.

## Control Flow

There is no runtime control flow in this chunk. Preprocessor expansion is the only ordering concern:

- For a register-field pair, consumers can form the shift/mask symbol names mechanically.
- `dcn36_resource.c` and `dmub_dcn36.c` include this header with `dcn_3_6_0_offset.h`, then populate register tables using helper macros.
- Hubp, hubbub, VMID, cursor, and perfmon code reference the logical field names via macro lists; the actual bit positions and masks resolve through this generated header.

The apparent sequence of definitions mirrors the hardware register map rather than an execution path: hubbub SDPIF/VM/ret-path definitions are followed by DC perfmon 6, HUBP/HUBPREQ/HUBPRET/CURSOR pipe 0, DC perfmon 7, and the beginning of HUBP/HUBPREQ pipe 1.

## State

This chunk defines static compile-time state: bit layouts for MMIO register fields. The state is not mutable at runtime, but mistakes here alter how driver code reads and writes hardware registers.

Important state groups:

- Memory fabric and VM state: SDPIF credits/status, physical request switches, framebuffer/AGP/local HBM apertures, 16 VM contexts, default/fault addresses, and per-HUBPREQ L1 TLB controls.
- Display surface state: pixel format, rotation, mirroring, alpha plane, tiling, viewport coordinates/dimensions, surface pitches, primary/secondary luma/chroma addresses, metadata addresses, VMIDs, DCC enable/independent-block fields, and TMZ protection bits.
- Flip and timing state: update locks, flip pending/interrupt/status, stereo flip controls, triple buffering, GSL, prefetch, vblank/flip/nominal delivery parameters, TTU/QoS levels, and UCLK p-state force controls.
- Buffer and power state: DET sizes/current sizes, compbuf size/error/read-state, reserved compbuf partitions for hubp/otg/mall/compbuf, hubbub/hubpreq/hubpret/cursor memory power controls and status.
- Diagnostics: DCHUBBUB CRC values, DCC statistics, perfmon counter values/states, debug fields, FORCE_IO status, HUBPREQ status registers, HUBP MALL status, and cursor DMDATA status.

Instance duplication is semantically significant. `HUBP0`/`HUBPREQ0` and `HUBP1`/`HUBPREQ1` mostly repeat the same field layout for different display pipes, while `CURSOR0_0` is the cursor sub-block for pipe 0 only in this range.

## Dependencies

This header fragment depends on the rest of `dcn_3_6_0_sh_mask.h` for the include guard and adjacent field definitions. It also depends on the matching generated offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`, because mask/shift macros are only useful with register offsets.

Visible downstream dependencies include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c`, which includes this file for DCN36 resource register setup.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c`, which includes this file and initializes DMUB register masks/shifts with `FD_MASK` and `FD_SHIFT`.
- Hubp and hubbub field-list headers such as `dcn31_hubp.h`, `dcn32_hubp.h`, `dcn31_hubbub.h`, and `dcn35_hubbub.h`, whose `*_SF(...)` entries resolve to these generated constants for shared DCN generations.
- VMID setup code uses the `DCN_VM_CONTEXT0_*` shape as the base VM context field contract.
- Cursor state save/restore and DMUB command structures use `CURSOR0_0_*` and `HUBPREQ0_CURSOR_SETTINGS` field names that align with this chunk's cursor and HUBPREQ definitions.

The file is generated hardware-description material. Neighbor DCN ASIC headers contain similar macro families, but the numeric values here are the DCN 3.6.0 contract and should not be inferred from another generation.

## Risks

- The chunk starts at line 7457 after earlier `DCHUBBUB_SDPIF_CFG0` shifts. Any standalone analysis that omits lines 7450-7456 will miss part of that register's field list.
- The chunk ends at line 9974 before the remaining `HUBPREQ1_DCN_VM_MX_L1_TLB_CNTL` shifts/masks and subsequent `HUBPREQ1` timing registers. Consumers need the next chunk for a complete `HUBPREQ1` register block.
- These macros directly control MMIO bit extraction and composition. An incorrect mask, shift, or field name can silently program the wrong hardware bits, affecting memory protection, DCC, page tables, flips, power gating, QoS, or cursor state.
- Repeated pipe instances create copy/paste risk. `HUBP0` and `HUBP1`, and `HUBPREQ0` and `HUBPREQ1`, must remain numerically consistent where the hardware layout is intended to match.
- Several fields are security- or protection-relevant, including TMZ, VMID, host VM security level, aperture ranges, page table base/start/end, fault handling, and system aperture unmapped access. Bad definitions can cause access faults or weaken isolation.
- Power and timing fields are sensitive to sequencing in driver code. Although this chunk has no logic, wrong field layouts can break waits, memory power transitions, flip completion detection, QoS programming, or underflow diagnostics.
- Some names encode historical or hardware-specific spellings and casing, for example `QoS_LEVEL_*`, `DMDATA`, `HUBPREQ`, and `HUBPRET`. Mechanical renaming for style would break macro-generation users.

## Unresolved Cross-Chunk References

- The complete `DCHUBBUB_SDPIF_CFG0` definition begins before line 7457.
- The complete `HUBPREQ1_DCN_VM_MX_L1_TLB_CNTL` definition and later `HUBPREQ1` registers continue after line 9974.
- Earlier chunks define the file guard, global generated-header context, earlier address blocks, and likely additional DCHUBBUB/HUBBUB register families used with this range.
- Later chunks are needed for the remaining pipe 1 timing/status registers and additional pipe instances beyond `HUBP1`/`HUBPREQ1`.
- Correct runtime behavior depends on matching offset macros, register helper definitions, and the specific DCN36 resource/DMUB/hubp/hubbub code paths that combine offsets with these masks and shifts.
