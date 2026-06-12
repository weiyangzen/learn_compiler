# Chunk Research: chunk_b5e700ff244c_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h`
Line range: 2955-5585

## Scope

This chunk is a middle slice of the generated DCN 4.2.0 register-offset header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, or executable statements.

The range begins inside an Azalia codec input-pin indexed-register block, then covers DC perfmon, DMU/DMCUB, interrupt, MMHUBBUB, HDA/Azalia stream/endpoint/controller, DCHUBBUB, VM request, and HUBP/HUBPREQ instance register offset blocks. It ends inside the `HUBPREQ2` block after `regHUBPREQ2_FLIP_PARAMETERS_6`, with that macro's `_BASE_IDX` partner on line 5586 outside this requested range.

## APIs And Data Defined

- The exported API surface is preprocessor symbols consumed by token-pasting register-table macros.
- Lines 2955-5585 contain 2,371 `#define` directives: 2,357 `reg*` symbols and 14 `ix*` symbols.
- The `reg<REGISTER>` constants define generated register offsets, for example `regDC_PERFMON0_PERFCOUNTER_CNTL 0x0000`, `regDMCUB_CNTL 0x01f6`, `regDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A 0x03ff`, and `regHUBPREQ0_DCSURF_PRIMARY_SURFACE_ADDRESS 0x060a`.
- The `reg<REGISTER>_BASE_IDX` constants select the base segment used by address-construction macros. In this whole chunk, every visible `_BASE_IDX` value is `2`.
- The opening `ixAZALIA_F2_CODEC_INPUT_PIN_*` constants are indexed Azalia codec node/register offsets without `_BASE_IDX` companions. They continue a family started before line 2955.

Major visible register families include:

- Azalia codec input-pin controls: HBR, multichannel enables, LPIB snapshot/status, infoframe, channel status, and input-pin parameter registers.
- DC performance monitors: `DC_PERFMON0`, `DC_PERFMON1`, `DC_PERFMON2`, `DC_PERFMON5`, `DC_PERFMON6`, and `DC_PERFMON7` blocks with repeated counter control, state, current-value, high, and low registers.
- DMU power and microcontroller control: power-gating domain config/status registers, DCPG interrupt controls, IP request controls, ZSC controls/status, clock-gating test controls, DMCUB/SMU interrupt controls, and DMCUB firmware/runtime registers.
- DMCUB register interface: region controls and addresses, inbox/outbox controls, scratch registers, GPINT data, timer, control/status, undefined-address fault address, LS wake interrupt, and memory power controls.
- Display interrupt handling: GPU timer read/start-position registers, `DISP_INTERRUPT_STATUS` continuation registers through `CONTINUE25`, and destination routing registers for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC/OTG, DIG/DIO/DCIO, HPD, AZ, AUX, DSC, and HPO.
- HDA/Azalia stream and endpoint blocks: output streams 0-15, output endpoints 0-7, input endpoints 0-7, controller registers, codec root command/response registers, FIFO size, wall clock, CRC controls, power controls, and audio clock gates.
- MMHUBBUB and writeback: MCIF writeback buffer-manager control/status, buffer addresses and sizes, watermarks, warmup controls, client arbiter controls, memory power controls, writeback clock/reset controls, and outstanding counters.
- DCHUBBUB/VM request: SDPIF aperture/location registers, return-path DCC/CRC/statistics/compbuf registers, arbitration and watermark registers, VM context 0-15 page-table base/start/end registers, VM fault/default-address registers, debug and perfmon controls.
- HUBP/HUBPREQ/HUBPRET/CURSOR instances: full HUBP0 and HUBP1 hubp, hubpreq, hubpret, cursor, and perfmon groups; HUBP2 hubp group; and most of HUBPREQ2 through `FLIP_PARAMETERS_6`.

## Control Flow

There is no runtime control flow in this chunk. Its effect is through compile-time macro expansion in DCN 4.2.0 display code.

The typical consuming flow is:

1. A DCN 4.2.0 implementation includes `dcn_4_2_0_offset.h` and `dcn_4_2_0_sh_mask.h`.
2. Local register-list macros paste symbolic names into `reg<name>` and `reg<name>_BASE_IDX`.
3. Address macros compute `BASE(reg<name>_BASE_IDX) + reg<name>`.
4. The computed addresses populate hardware register tables or are used in MMIO read/write/update helpers.

Visible consumers include DCN 4.2 resource setup, IRQ service, GPIO factory/translation, clock manager, and DMUB support. For example, `dcn42_resource.c`, `irq_service_dcn42.c`, `hw_factory_dcn42.c`, `hw_translate_dcn42.c`, `dcn42_clk_mgr.c`, and `dmub_dcn42.c` include this offset header and use `BASE(...) + reg...` patterns.

## State And Data Effects

- The chunk has no mutable C state and performs no direct reads or writes.
- Its constants become compile-time data for MMIO address calculation.
- Hardware state reached through consumers includes display microcontroller state, power-gating domains, interrupt routing, writeback buffers, HDA audio streams, DCHUBBUB memory arbitration and VM tables, HUBP plane fetch state, surface address state, cursor state, and performance counters.
- Offset/base-index pair integrity is part of the state contract. A correct offset with the wrong base index would target a different address segment; in this chunk all visible base-index partners select segment `2`.
- Repeated instance layouts are semantically important. HUBP/HUBPREQ/HUBPRET/CURSOR instance 0 starts around offsets `0x0588`/`0x0608`, instance 1 around `0x06a0`/`0x06e0`, and instance 2 around `0x0770`/`0x07bf`.

## Dependencies

- Matching field masks and shifts live in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`; this chunk only defines register locations, not bit meanings.
- Register address construction depends on base-address macros and tables such as `BASE(...)`, `BASE_INNER(...)`, and generated `DCE_BASE`-style segment data supplied by the AMD display code.
- Token-pasting consumers require exact macro names and suffixes. Many macros are referenced indirectly by register-list macros rather than by direct textual name, so local search may under-report usage.
- The opening `ixAZALIA_F2_CODEC_INPUT_PIN_*` constants depend on indexed-register access paths rather than the `reg*`/`_BASE_IDX` address construction pattern.
- Neighbor DCN offset headers define similar ASIC maps, but this file is the DCN 4.2.0 contract and cannot be mechanically replaced by another version without checking offset differences.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. Any numeric offset, instance number, or `_BASE_IDX` change can silently route MMIO to the wrong hardware register.
- Offset macros and `_BASE_IDX` macros must remain paired for `reg*` definitions. The visible count is intentionally unbalanced here because the chunk starts after an indexed Azalia family has begun and ends before `regHUBPREQ2_FLIP_PARAMETERS_6_BASE_IDX`.
- All visible `_BASE_IDX` values are `2`; introducing a different value inside this slice would be suspicious unless backed by the generator/source database.
- Gaps in offset sequences are not automatically errors. Examples include VM/TLB and HUBPREQ gaps where reserved or absent registers are likely omitted.
- Some repeated register shapes are intentional and used by instance table construction. A copy/paste or generation error in one instance can compile cleanly while targeting the wrong HUBP plane, cursor, or request path.
- Shared or alias-style names exist in the wider file and HDA/Azalia families; duplicate offset values should be checked against block semantics before being treated as defects.
- This chunk is not independently compilable. It lacks the header prologue/include guard opening and the closing `#endif`, and it contains partial macro families at both boundaries.

## Unresolved Cross-Chunk References

- Lines before 2955 contain the start of the file, include guard, early `reg*` address blocks, and the earlier Azalia codec input-pin macros that this chunk continues.
- Line 5586 contains `regHUBPREQ2_FLIP_PARAMETERS_6_BASE_IDX`; later lines continue `HUBPREQ2`, then `HUBPRET2`, cursor/perfmon blocks, later HUBP instances, and the file closing guard.
- Field-level behavior for every register remains outside this chunk in `dcn_4_2_0_sh_mask.h`.
- Absolute MMIO addresses cannot be resolved from this chunk alone because base segment tables and `BASE(...)` definitions are external.
- The generated source database for DCN 4.2.0 is not present in the chunk, so reserved offsets, omitted registers, and ASIC-version-specific differences must be validated against the generator or authoritative hardware register specification.
