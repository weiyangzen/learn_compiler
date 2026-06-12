# Chunk Research: chunk_8aede5ec886f_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`
Line range: 4753-7221

## Scope

This chunk is a macro-only portion of the DCN 3.1.2 shift/mask header. It defines C preprocessor constants for hardware register bit positions and masks. There are no functions, structs, enums, storage definitions, include directives, or executable statements in this range.

The chunk starts inside the `DCPG_INTERRUPT_DEST` register definition: domain 0-2 power-up shifts are before line 4753, while the remaining domain 3-7 shifts, power-down shifts, and all visible masks are in this chunk. It ends at the first `VGA_STATUS__VGA_MEM_ACCESS_STATUS__SHIFT` macro; the rest of `VGA_STATUS` is in the next chunk.

## APIs And Data Defined

- The public API is the generated macro namespace. Each field is represented as `<REGISTER>__<FIELD>__SHIFT` and/or `<REGISTER>__<FIELD>_MASK`, intended for register pack/unpack helpers in AMDGPU display code.
- Interrupt destination macros cover DCPG power domains, MMHUBBUB, writeback, DCHUB/HUBP vblank/vline/timeout/perf counters, DPP perf counters, MPC/OPP/OPTC/OTG, DIG, I2C/DDC/HPD, DIO/DCIO, audio, AUX, DSC, and HPO interrupt routing.
- `dce_dc_dmu_dmu_misc_dispdec` macros define display microcontroller and power-management fields such as `CC_DC_PIPE_DIS`, `DMU_CLK_CNTL`, `DMU_MEM_PWR_CNTL`, DMCU/SMU interrupt controls, Z-state controls, deep-sleep force controls, and ZSC/fence status.
- `dce_dc_dmu_dc_pg_dispdec` macros define power-gating configuration/status for domains 0-3 and 16-18, plus DCPG interrupt status and mask/clear controls for those domains.
- `dce_dc_dmu_dmcub_dispdec` macros define DMCUB region offsets, top addresses, code-window base/top/offset registers, interrupt enable/ack/status/type registers, external interrupt metadata, fault-address registers, security/reset controls, inbox/outbox base/size/read/write pointers, timers, scratch registers 0-15, GPINT data, memory power, processor ID, and soft reset.
- `dce_dc_wb0_dispdec_dwb_top_dispdec` macros define DWB enable/clock/memory power, frame-capture mode and crop geometry, update lock/pending state, CRC control/value/masks, output format/range, MMHUBBUB backpressure counting, host read rate, overflow status/counter, soft reset, and debug selection.
- `dce_dc_wb0_dispdec_dwbcp_dispdec` macros define DWB color-processing controls: HDR multiplier, gamut-remap modes/coefficient format, gamut-remap matrix A/B coefficient registers, output gamma control/LUT access, RAM A and RAM B start/end/offset controls, and paired exponential-region LUT offset/segment fields for regions 0-33.
- `dce_dc_wb0_dispdec_wb_dcperfmon_dc_perfmon_dispdec` macros define DC perf counter and perf monitor controls for WB perfmon instance 3, including event selection, counted value selection, run/stop controls, counter state selectors, report count, interrupt status/ack fields, current value high/low fields, and read selection.
- `dce_dc_mmhubbub_vga_dispdec` begins VGA-related macros: render/blink controls, sequencer reset behavior for D1-D6, VGA mode controls, surface pitch/height, base addresses, HDP/cache controls, D1/D2 VGA mode controls, and the first `VGA_STATUS` shift.

## Control Flow

There is no C control flow in this chunk. Runtime control flow is indirect: driver code that includes this header chooses these masks and shifts while reading, writing, polling, acknowledging, or routing hardware registers.

The implied hardware control paths are:

- Interrupt-routing fields select destinations for display, audio, AUX, DSC, DMCUB, writeback, HUBP, and power-domain events.
- Power-gating paths use domain config/status macros to force domains on, request gating, inspect desired power state, and inspect PGFSM status.
- DCPG interrupt paths use occurred/status macros with mask and clear fields to suppress or acknowledge power-up/power-down events.
- DMCUB boot and communication paths program memory regions, code windows, inbox/outbox rings, scratch registers, timers, GPINT payloads, fault clears, security reset, and interrupt type/status/ack fields.
- DWB capture paths configure frame capture, cropping, first-pixel delay, update locking, CRC capture, output format/range, overflow interrupt handling, and soft reset.
- DWB color-processing paths configure gamut-remap matrices and OGAM LUT/RAM region segmentation.
- Perfmon paths configure event selection, counter run conditions, counter state selection, interrupt generation/acknowledgement, and counter value reads.
- VGA paths configure legacy VGA rendering, reset blanking/sync suppression, memory aperture, surface addressing, HDP/cache behavior, and D1/D2 VGA output controls.

## State And Data Effects

- The chunk itself creates no runtime state and has no side effects beyond defining preprocessor names.
- The macros describe mutable MMIO register state. Writes through consumers can affect interrupt delivery, display power gating, DMCUB firmware boot/IPC, writeback capture, color conversion/gamma output, perf counter collection, and legacy VGA behavior.
- Several fields are status/readback-like by name: interrupt status/occurred bits, power-gating status, clock-on bits, ZSC/fence status, DMCUB interrupt/fault/status fields, DWB update pending/current mode/overflow status, perf counter active/state/status bits, and VGA access/status fields.
- Several fields are command/ack/clear-like by name: DCPG interrupt clear bits, DMCUB interrupt ack and fault clear bits, DWB overflow ack, perf counter ack, soft reset bits, and cache invalidate bits. These should be treated as action fields rather than ordinary persistent configuration.
- Many registers pack unrelated controls into one 32-bit word. Callers must preserve reserved and unrelated bits during read-modify-write operations.

## Dependencies

- This file only provides masks and shifts. Register addresses for the same DCN 3.1.2 blocks are expected in companion `*_offset.h`/register headers outside this chunk.
- Consumers depend on AMDGPU/DC register access helpers that combine a field value with the corresponding mask and shift before MMIO access.
- The generated naming convention is part of the dependency surface: prefixes such as `DCPG`, `DMCUB`, `DWB`, `DC_PERFMON3`, and `VGA` identify hardware blocks, while repeated suffixes encode instances, domains, counters, windows, or color regions.
- Correct interpretation depends on the surrounding ASIC register specification. This chunk does not define legal enum values for multi-bit fields such as clock selectors, interrupt types, perf event selectors, memory power states, output formats, or VGA modes.
- Cross-file display code must pair these field macros with the correct register instance. For example, this chunk's DWB/DC_PERFMON3 macros are scoped to WB0-related address blocks, not a generic all-WB alias by themselves.

## Risks And Invariants

- Boundary risk: line 4753 starts after the first three `DCPG_INTERRUPT_DEST` power-up shift macros. Any complete register-level summary must merge this chunk with the previous one.
- Boundary risk: line 7221 only includes the first `VGA_STATUS` shift. The remainder of `VGA_STATUS` shifts and masks are in the next chunk.
- Macro names are ABI-like for in-tree users. Renaming, deleting, or changing generated spelling breaks callers that refer to exact field names.
- Mask/shift pairs must remain numerically consistent. A correct name with an incorrect bit position can silently corrupt display hardware programming.
- Repeated field families are high-risk for copy/paste mistakes: DCPG domains 0-3 and 16-18, HUBP instances 0-7, OTG instances 0-5, DMCUB code windows 0-7, scratch registers 0-15, DWB OGAM regions 0-33, and perf counters 0-7 all depend on exact numeric sequencing.
- Full-width masks such as `0xFFFFFFFFL` represent whole-register payloads or addresses. Callers should not assume these are narrow fields that can be safely combined with other fields in the same register.
- Action/status fields sharing one register require careful write semantics. Clearing an interrupt or fault bit while updating masks or type fields can acknowledge events unintentionally.
- Power, reset, clock-gating, DMCUB memory, DWB output, and VGA memory fields can disrupt display operation if programmed out of sequence.
- Multi-bit fields without enum definitions in this chunk are under-specified; wrong values may be syntactically valid C but invalid for the hardware.

## Unresolved Cross-Chunk References

- The first part of `DCPG_INTERRUPT_DEST` is before line 4753, including the comment header and domain 0-2 power-up shift macros.
- The rest of `VGA_STATUS` follows line 7221, including additional shifts and masks for VGA register/display switch/auto-trigger status.
- Earlier address blocks in this file likely define additional interrupt destination groups and surrounding DCN registers needed for a full file-level map.
- Companion offset/address headers are required to bind these field macros to actual MMIO register addresses.
- Runtime users and sequencing rules are outside this macro-only chunk; the chunk does not show which fields AMDGPU programs during DMCUB boot, DWB setup, power gating, interrupt handling, perfmon setup, or VGA transitions.
