# Chunk Research: chunk_b40c2a18ac64_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 1-2509

## Scope

This chunk is the opening portion of the generated DCN 3.1.6 shift/mask header. It starts the include guard `_dcn_3_1_6_SH_MASK_HEADER` and defines preprocessor constants of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

There are no C functions, structs, enums, inline helpers, runtime branches, or storage definitions in this range. The file provides compile-time bitfield metadata consumed together with the matching offset header, especially through `FD_MASK`, `FD_SHIFT`, and register-table macros in AMD display code.

## APIs And Exposed Constants

The visible "API" is a set of generated macros for DCN316 hardware register fields. Major groups covered in this chunk are:

- Header/license and include guard setup at lines 1-27.
- HDA/Azalia controller 0 register fields at lines 29-279, including global capabilities/version, payload capability, controller reset and flush controls, interrupt control/status, wall clock, stream synchronization, CORB/RIRB DMA rings, immediate command/response registers, DMA position buffer base address, and wall-clock alias.
- HDA endpoint, input endpoint, and root immediate command interface fields for instance 0 at lines 281-305.
- Legacy VGA/mmhubbub VGA decode fields at lines 308-425, including VGA memory read/write page addresses, indexed CRTC/SEQ/GRPH/DAC registers, general feature/control/status fields, attribute registers, and mirrored `_1` VGA decode definitions.
- HDA/Azalia controller 1 and endpoint/root fields at lines 428-541. This mostly mirrors the controller 0 CORB/RIRB, immediate command, DMA position, and alias fields, but begins at the controller ring and immediate-command subset rather than repeating all global capability/version fields.
- HDA output stream descriptor fields for streams `AZSTREAM0_1` through `AZSTREAM7_1` at lines 544-1037. Each stream exposes the same descriptor layout: control/status bits, link position, cyclic buffer length, last valid index, FIFO size, audio format fields, BDL lower/upper base addresses, and link-position alias.
- DCCG/DFS display clock fields beginning at line 1040, including `DENTIST_DISPCLK_CNTL` divider/change handshake fields.
- DCCG clock, DTO, gate, reset, and timing fields at lines 1064-2040. Covered registers include PHY PLL pixel clock resync controls for PHY A-G, DP/HDMI stream clock controls, DP reference clock controls, gate-disable registers 1-4, display/SOC/ref/sym clock CGTT delay controls, DCCG perf controls, DS/GTC/DSC/DPP/DTB/audio DTO phase/modulo controls, OTG0-OTG3 pixel-rate controls, SYMCLK controls, DCCG soft reset, vsync counter/latch controls, test clock selection, and DIO FIFO error fields.
- DCCG display performance monitor instances `DC_PERFMON0` and `DC_PERFMON1` at lines 2043-2316. Each instance exposes perf counter control, secondary control, state, perfmon control, interrupt/misc/high/low value fields.
- DMCU/DMU microcontroller register fields at lines 2319-2509. This includes DMCU reset/enable/status, firmware start/end/ISR/checksum address fields, ERAM/IRAM host access controls and data windows, event trigger fields, internal interrupt status fields, static-screen interrupt controls, and the beginning of `DMCU_INTERRUPT_STATUS`.

## Control Flow

There is no executable control flow in this chunk. The closest control-related semantics are hardware control bits encoded as masks and shifts:

- HDA controller control flow is represented by fields such as controller reset, flush control/status, CORB/RIRB DMA enable, command busy/result valid, response interrupt, stream run/reset, FIFO ready/error, and descriptor error bits.
- DCCG clock control sequencing is represented by divider change toggles/done bits, ramp done, DTO enable/status bits, gate-disable bits, soft-reset bits, and vsync latch interrupt/clear bits.
- DMCU firmware/interrupt sequencing is represented by reset/enable/status bits, host RAM access enable and auto-increment bits, software interrupt trigger bits, and interrupt occurred/clear/status bits.

Actual ordering, polling, locking, and MMIO access logic lives outside this generated header in AMD display and DMUB code.

## State

This chunk declares no software state. It describes hardware-visible state through bit positions in MMIO registers:

- HDA audio state: controller capabilities, ring buffer pointers, DMA base addresses, stream descriptor state, immediate command status, and interrupt status.
- VGA compatibility state: indexed VGA register data/status fields and memory page address fields.
- DCCG state: clock source selections, dividers, DTO phase/modulo values, clock gate disables, reset state, perfmon state, vsync latch values, and error/status counters.
- DMCU state: microcontroller reset/wait/stop status, firmware address/checksum values, ERAM/IRAM access windows, internal interrupt lines, static-screen interrupt status, and interrupt clear bits.

Because these are macros, the state is only meaningful when paired with the matching register offsets and used by MMIO read/modify/write helpers.

## Dependencies

Direct dependencies are minimal:

- The include guard prevents duplicate macro definitions.
- The macros depend on the generated DCN316 register naming contract and on callers including the matching `dcn_3_1_6_offset.h` for register addresses/base indices.
- Direct include sites found in this repo include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`.
- `dmub_dcn316.c` includes this header with the offset header, then populates `dmub_srv_dcn316_regs` using `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)` over DCN31/DMUB register field lists.
- `dcn316_resource.c` includes this header before `reg_helper.h`, allowing local register construction macros to bind DCN316 addresses and fields into DC resource objects.

There are no local includes inside this header. Its consumers provide the macro machinery that concatenates register and field names.

## Risks

- This is generated hardware metadata. A one-bit error in a `_SHIFT` or `_MASK` can silently corrupt MMIO read/modify/write behavior, clock programming, interrupt clearing, audio DMA setup, or DMCU access.
- Several fields share the same bit for status and clear/ack semantics, for example DCCG vsync latch interrupt/clear and DMCU interrupt occurred/clear fields. Callers must know whether a register is read-only, write-one-to-clear, or read/write from hardware documentation or adjacent driver code; this header only exposes bit positions.
- Many repeated register families differ only by instance suffix, such as `AZSTREAM0_1` through `AZSTREAM7_1`, PHY A-G, OTG0-OTG3, and perfmon0/1. Copy/paste or generator drift can create instance-specific mismatches that are hard to spot in review.
- Macro names are globally visible after include. Reusing generic register names such as `DMCU_CTRL`, `DCCG_GATE_DISABLE_CNTL`, or `DENTIST_DISPCLK_CNTL` across ASIC headers can collide if incompatible ASIC mask headers are included in the same translation unit.
- Some mask constants use high-bit values with `L` suffix, such as `0x80000000L`. On platforms where `long` width/sign handling differs, consumers should keep values in the unsigned MMIO helper path. Linux kernel builds normally account for this, but ad hoc tooling may not.
- The line range ends in the middle of the `DMCU_INTERRUPT_STATUS` register definition, so any consumer/research summary for that register must join with the next chunk to see the remaining fields and masks.

## Unresolved Cross-Chunk References

- The matching address constants are in `dcn_3_1_6_offset.h`, not this chunk. Any full API map needs both files.
- `DMCU_INTERRUPT_STATUS` begins at line 2490 but is incomplete at line 2509; subsequent fields and all masks after the visible `DCPG_IHC_DOMAIN2_POWER_UP_INT_OCCURRED` line are in the next chunk.
- The remainder of `dcn_3_1_6_sh_mask.h` likely continues DMCU and many other DCN316 register blocks. This chunk does not cover later HUBP/DPP/OPP/MPC/OTG/resource-specific fields if present later in the file.
- Actual register use is indirect through macro expansion in DCN316 resource, DMUB, DCCG, audio, and panel-control code. This chunk alone cannot determine all call paths that program each field.
