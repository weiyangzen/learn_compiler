# Chunk Research: chunk_6bfea5984b25_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`
Line range: 1-2690

## Scope

This chunk is the opening slice of the generated DCN 3.1.6 register-offset header. It starts with the AMD MIT-style license, opens the `_dcn_3_1_6_OFFSET_HEADER` include guard, and defines C preprocessor constants for DCN 3.1.6 display, audio, DMCU/DMCUB, writeback, MMHUBBUB, DCHUBBUB, and VM register offsets.

The range is data-only preprocessor content. It contains no C functions, structs, enums, global objects, inline helpers, or executable statements. The chunk ends inside the DCHUBBUB SDPIF/VM register block after `regDCN_VM_CONTEXT15_PAGE_TABLE_START_ADDR_LO32_BASE_IDX`; the remaining context 15 end-address/default/fault registers and the closing include guard are outside this requested range.

## APIs And Data Defined

The public API surface is a large set of `#define` constants named like `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX`.

- `reg<REGISTER>` constants hold register offsets, for example `regDMCUB_INBOX0_BASE_ADDRESS 0x01d0`, `regAZF0STREAM0_AZALIA_STREAM_INDEX 0x035e`, `regDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A 0x04fd`, and `regDCN_VM_CONTEXT15_PAGE_TABLE_START_ADDR_LO32 0x05c6`.
- `reg<REGISTER>_BASE_IDX` constants hold the DCN base segment selector used by token-pasting register-table macros. Values visible in this chunk include `0`, `1`, `2`, and `3`.
- The chunk contains 2,353 visible `#define` lines: 1,176 register-offset macros, 1,176 `BASE_IDX` macros, and the include-guard definition. There is no unpaired register macro at the line-2690 boundary.
- Several names intentionally alias the same offset, especially HDA/Azalia and legacy VGA indexed/data registers. Examples include Azalia global capability/version aliases at `0x4b7000`, CORB/RIRB register field aliases, and VGA aliases such as `regCRTC8_IDX`/`regCRTC8_DATA` and `regATTRDW`/`regATTRX`/`regATTRDR`.

Major visible register families include:

- Early HDA/Azalia decoder blocks using `BASE_IDX 3`: AZ controller 0, endpoint/root immediate command aliases, input endpoint aliases, and wall-clock/CORB/RIRB/controller registers.
- Legacy VGA/MMHUBBUB blocks: memory read/write page addresses, indexed VGA ports, render/mode/security/status/control registers, VGA source selection, and VGAIF/MCIF controls.
- HDA/Azalia controller and stream blocks using relative base `0`: AZ controller 1, endpoint/input/root aliases, and output stream descriptors 0-7 with control/status, link position, cyclic buffer length, format, BDL pointer, and link-position alias registers.
- DCCG clocking and timing registers: pixel-rate resync controls, DP/DTB/HDMI DTO phase and modulo registers, DISPCLK/DPPCLK/DSCCLK/DTBCLK controls, audio DTO, VSYNC latch/counter controls, soft reset, and SYMCLK clock-enable/disable controls.
- DC performance monitor instances `regDC_PERFMON0_*` through `regDC_PERFMON6_*`, with repeated counter control/state/value/high/low register shapes across DCCG, DMU, writeback, MMHUBBUB, audio, and DCHUBBUB blocks.
- DMU, DMCU, RBBMIF, and DMCUB registers: firmware address ranges, RAM access, mailbox/master/slave communication, interrupt controls, timer/scratch registers, secure controls, memory-region offsets/tops, region 3 code-window addresses, inbox/outbox pointers, and fault/status registers.
- Writeback/display writeback blocks: DWB top control, scaler/tap/filter setup, color conversion and gamut remap coefficients, output gamma LUT/index/control, ROM A/B gamma region and slope registers, and writeback performance monitor registers.
- MCIF writeback/MMHUBBUB blocks: buffer manager status/control, buffer Y/C addresses and high addresses, luma/chroma sizes, buffer resolutions, arbitration, p-state/watermark/QoS, warmup, memory power/clock/reset, outstanding counters, and return-path DCC/CRC/test registers.
- Azalia F0 display-audio blocks: controller/root function parameters and codec verbs/responses, stream index/data pairs 0-15, endpoint index/data pairs 0-7, input endpoint index/data pairs 0-7, audio port connectivity, GTC group offsets, clock control, and audio performance monitor registers.
- DCHUBBUB and VM blocks: arbitration watermarks A-D, self-refresh and DRAM clock-change controls, host VM, surface-check addresses, VTG controls, timeout detection, SDPIF aperture/location registers, return-path and DCC controls, VM request/status/debug registers, and VM contexts 0-15 through the context 15 page-table start low register.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time flow is the include guard opened at lines 24-25, whose closing `#endif` is beyond this chunk.

The effective consuming flow is:

1. DCN 3.1.6-specific C files include `dcn_3_1_6_offset.h` with the matching `dcn_3_1_6_sh_mask.h`.
2. Register-list macros paste symbolic register names into `reg<name>` and `reg<name>_BASE_IDX`.
3. Base-address helpers combine `BASE(reg<name>_BASE_IDX)` with `reg<name>` to produce absolute MMIO offsets for register tables.
4. Display, DMUB, audio, writeback, hubbub, interrupt, VM, and clock code uses those tables through normal AMD display register read/write/update helpers.

This chunk therefore changes runtime behavior only indirectly. An incorrect offset or base segment can redirect later MMIO accesses to the wrong hardware register, altering display initialization, DMCUB communication, clock programming, audio routing, writeback programming, VM setup, memory-arbitration watermarks, or interrupt/status handling.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants are compile-time data for hardware address calculation.

State affected by consumers includes DCCG clocks/DTOs, DMCU/DMCUB firmware and mailbox state, power-gating domains, DC interrupt routing/status, writeback buffer programming, MCIF/MMHUBBUB memory request behavior, Azalia audio controller/codec/stream state, DCHUBBUB arbitration and timeout state, and DCN VM context page-table programming.

The paired `BASE_IDX` values are part of the register-address contract. The same numeric offset can refer to different absolute addresses if paired with a different base segment, and this header intentionally mixes segment indexes for different address spaces.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c` includes this header and uses `REG_OFFSET_EXP(reg_name) (BASE(reg##reg_name##_BASE_IDX) + reg##reg_name)` to populate DMUB DCN 3.1 register tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` includes this header for the DCN 3.1.6 display resource implementation.
- The matching field-definition header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`; it supplies masks and shifts for many registers whose offsets are defined here.
- DCN base segment values are supplied by consumers, for example `DCN_BASE__INST0_SEG0` through `DCN_BASE__INST0_SEG5` in the visible DCN 3.1.6 consumers. This header supplies segment indexes, not base addresses.
- Register access depends on common AMD display infrastructure such as register-list macros, `reg_helper.h`, DMUB register-table setup, and lower-level MMIO read/write/update helpers.
- Neighbor DCN offset headers such as `dcn_3_1_2_offset.h`, `dcn_3_1_4_offset.h`, `dcn_3_2_0_offset.h`, and later DCN generations share much of the generated shape but have ASIC-specific differences and must not be treated as interchangeable.

## Risks And Invariants

- The main invariant is generated-register-map fidelity. Changing any numeric offset or `BASE_IDX` can silently program the wrong register.
- Macro names are API. Token-pasting consumers require exact `reg` prefixes, instance numbers, block names, and `_BASE_IDX` suffixes.
- Duplicate offsets are often intentional aliases. Generic duplicate-value checks need block and semantic awareness, especially for HDA/Azalia and legacy VGA registers.
- `BASE_IDX` values are not cosmetic. DCN 3.1.6 consumers combine these indexes with hard-coded segment base constants; a correct offset with the wrong segment still resolves to the wrong absolute MMIO address.
- Repeated instance blocks have regular but hardware-specific strides, such as Azalia streams/endpoints/input endpoints and VM contexts. Copying offsets across instances without preserving the generated stride can compile cleanly while targeting the wrong instance.
- The chunk includes security- and fault-adjacent DMCUB/VM registers. Incorrect addresses for `DMCUB_SEC_CNTL`, fault-address/status registers, or VM page-table context registers could affect firmware isolation, fault diagnosis, or GPU virtual-memory programming.
- The file is generated-style preprocessor data. Manual cleanup, renaming, or sorting risks breaking compile-time token-pasting assumptions even if the resulting text looks more regular.
- This range is not a complete standalone header because the include guard closes later in the file.

## Unresolved Cross-Chunk References

- The DCN VM context 15 register sequence continues after line 2690 with `regDCN_VM_CONTEXT15_PAGE_TABLE_END_ADDR_HI32`, `regDCN_VM_CONTEXT15_PAGE_TABLE_END_ADDR_LO32`, default address registers, VM fault controls/status/address registers, and later blocks.
- The rest of `dcn_3_1_6_offset.h` after this chunk contains additional DCN 3.1.6 blocks and the final `#endif`; full register-map completeness cannot be checked from this slice alone.
- Field-level meanings, valid values, and bit layouts are outside this file and must be checked in `dcn_3_1_6_sh_mask.h` and the consuming DC/DMUB code.
- Absolute MMIO addresses cannot be resolved from this chunk alone because segment base constants and `BASE(...)` are defined by consumers.
- The generator or source register database is not visible here, so the authoritative reason for gaps, aliases, skipped region numbers, and block-specific base indexes remains external.
