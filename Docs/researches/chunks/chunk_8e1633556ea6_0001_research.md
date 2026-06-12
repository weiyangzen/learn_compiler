# Chunk Research: chunk_8e1633556ea6_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`
Line range: 1-2678

## Scope

This chunk is the opening slice of the generated DCN 3.0.2 register-offset header. It starts with the AMD MIT-style license, opens the `_dcn_3_0_2_OFFSET_HEADER` include guard, and then defines preprocessor constants for display-core register offsets and their `*_BASE_IDX` segment selectors.

The range is data-only C preprocessor content. It contains no structs, functions, inline helpers, enums, or executable statements. The visible address blocks cover early display register groups: VGA/MMHUBBUB, DCCG clocking, DMU/DMCU/DMCUB, interrupt handling, writeback/MMHUBBUB, HDA/Azalia audio, DCHUBBUB, VM request, HUBP0, HUBP1, and the beginning of HUBP2. The chunk ends mid-pair at `mmHUBP2_DCHUBP_REQ_SIZE_CONFIG_C`; that macro's corresponding `mmHUBP2_DCHUBP_REQ_SIZE_CONFIG_C_BASE_IDX` is outside this requested range.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named like `mm<REGISTER>` and `mm<REGISTER>_BASE_IDX`.
- `mm<REGISTER>` constants hold register offsets, for example `mmDCCG_AUDIO_DTO0_PHASE 0x00ac`, `mmDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A 0x0509`, and `mmHUBP0_DCSURF_PRI_VIEWPORT_START 0x05e9`.
- `mm<REGISTER>_BASE_IDX` constants hold the segment index used by register-construction macros in display code. In this chunk the most visible values are `0`, `1`, and `2`; most DCN display blocks use base index `2`, while earlier VGA/DCCG definitions also use indexes `0` or `1`.
- The chunk has 2,380 visible `#define` lines including the include guard. Excluding the guard, it contains 1,190 non-`BASE_IDX` offset-style macros and 1,189 visible `BASE_IDX` macros; the one-count difference is caused by the chunk ending immediately after an offset macro.
- Several register names intentionally share the same offset, especially legacy VGA indexed/data aliases such as `mmCRTC8_IDX`/`mmCRTC8_DATA`, `mmATTRDW`/`mmATTRX`/`mmATTRDR`, and `mmGENMO_WT`/`mmGENS0`/`mmGENENB`.

Major visible register families include:

- VGA and legacy indexed register aliases: `mmVGA_*`, `mmD1VGA_CONTROL` through `mmD6VGA_CONTROL`, `mmCRTC8_*`, `mmSEQ8_*`, `mmDAC_*`, `mmGEN*`.
- DCCG display clocking and DTO controls: PHY PLL pixel-rate resync, DP DTO phase/modulo registers, DISPCLK/DPPCLK/DSCCLK DTO controls, audio DTO, VSYNC latch/counter registers, soft reset, and SYMCLK clock enable/disable controls.
- DC perf monitors: `mmDC_PERFMON0_*` through `mmDC_PERFMON7_*` appear in repeated address blocks with the same counter/control/status shape.
- DMU/DMCU/DMCUB firmware and mailbox registers: power-gating domains, DMCU firmware/RAM access, interrupt masks, master/slave communication registers, DMCUB memory regions, inbox/outbox registers, scratch registers, timer registers, and fault/status registers.
- Interrupt handling and destinations: `mmDISP_INTERRUPT_STATUS*`, GPU timer snapshot positions, block-specific interrupt destination registers, and DMCU interrupt routing.
- MMHUBBUB/MCIF writeback and VGA interface: MCIF writeback buffer manager, buffer addresses and sizes, watermarks, warmup configuration, memory power/clock/reset controls, and outstanding counters.
- HDA/Azalia audio: stream index/data pairs for streams 0-15, output endpoint pairs 0-7, input endpoint pairs 0-7, controller registers, root codec verbs/responses, wall clock, FIFO, and performance monitor block.
- DCHUBBUB and VM: SDPIF address/aperture registers, return-path DCC/CRC controls, arbitration/watermark registers, VTG controls, timeout/debug/performance controls, VM context 0-15 page table registers, default/fault address registers.
- HUBP instances: complete HUBP0 and HUBP1 hubp/hubpreq/hubpret/cursor/perfmon register groups and the start of HUBP2 hubp registers.

## Control Flow

There is no runtime control flow in this chunk. These macros are consumed by C code that constructs MMIO register addresses at compile time or initialization time.

The typical consuming flow is:

1. A DCN 3.0.2 source file includes `dcn_3_0_2_offset.h` and the matching `dcn_3_0_2_sh_mask.h`.
2. Register-list macros paste a symbolic register name into `mm<name>` and `mm<name>_BASE_IDX`.
3. Helper macros combine the offset with a base segment, commonly using expressions shaped like `BASE(mm<name>_BASE_IDX) + mm<name>` or `DCE_BASE.instance[0].segment[mm<name>_BASE_IDX] + mm<name>`.
4. The resulting addresses are stored in register tables or passed to MMIO read/write/update helpers.

This chunk therefore influences control flow only indirectly: a bad offset or base index sends later register access to the wrong hardware address, which can change display initialization, clock programming, memory request scheduling, VM setup, cursor behavior, audio setup, or interrupt handling.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data used to derive hardware MMIO addresses.
- State affected by consumers includes display clocks and DTOs, power-gated domains, DMCU/DMCUB firmware control, DCHUBBUB arbitration and watermarks, VM context programming, MCIF writeback buffers, HDA/Azalia audio registers, HUBP surface/cursor/request state, and DC performance counters.
- The paired `*_BASE_IDX` values are part of the address calculation state: the same offset value can mean a different absolute register if paired with the wrong segment index.
- Because this is a generated header, ordering is not itself an executable invariant, but consistent naming and paired macro presence are required by token-pasting consumers.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c` includes this header for the DCN 3.0.2 resource implementation.
- The matching bitfield header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`; it supplies masks and shifts for many of the registers whose offsets are defined here.
- Base-address data comes from generated SoC base structures/macros such as `DCE_BASE`, `BASE(...)`, or related per-IP base macros. This header only supplies the segment index, not the segment address table.
- Register access depends on AMD display helpers such as `dm_read_reg_func`, `dm_write_reg_func`, `generic_reg_update_ex`, and register-table initialization macros in the DC code.
- Neighbor generated offset headers such as `dcn_3_0_0_offset.h`, `dcn_3_0_1_offset.h`, and `dcn_3_0_3_offset.h` define closely related register maps; many offsets in this chunk match those variants, but DCN 3.0.2 must still be treated as its own ASIC contract.

## Risks And Invariants

- The main invariant is exact generated-register-map fidelity. Changing one numeric offset or base index can silently redirect MMIO to the wrong register.
- Offset/base pairs must remain paired. This requested range ends before the base-index macro for `mmHUBP2_DCHUBP_REQ_SIZE_CONFIG_C`, so chunk-local checks will falsely report an unmatched offset unless they account for cross-chunk continuation.
- Token-pasting consumers require exact macro names. Renaming a macro, changing an instance number, or changing suffix order can break compilation even if the numeric value remains correct.
- Shared offsets are sometimes intentional aliases, especially in VGA and indexed/data blocks. A duplicate-value detector must not assume every repeated offset is an error.
- Some repeated blocks are instance-strided, such as HUBP0 at base address `0x0`, HUBP1 at `0x370`, and HUBP2 beginning at `0x6e0`. Copying one instance's names or base indexes into another instance incorrectly would compile but target the wrong plane.
- Performance monitor blocks repeat a common register shape with different prefixes and base addresses. Consumers may depend on that regularity when building register tables.
- The include guard opens in this chunk but closes far later in the file. This range is not a syntactically complete standalone header.
- Manual formatting or regeneration must preserve the `mm` prefix and `_BASE_IDX` suffix convention because those are part of the macro API, not decoration.

## Unresolved Cross-Chunk References

- The rest of `dcn_3_0_2_offset.h` after line 2678 contains the missing `mmHUBP2_DCHUBP_REQ_SIZE_CONFIG_C_BASE_IDX`, the remainder of HUBP2, later HUBP instances, additional display blocks, and the closing `#endif`.
- The matching `dcn_3_0_2_sh_mask.h` bit definitions are outside this chunk; field-level semantics cannot be verified from offsets alone.
- Absolute register addresses cannot be resolved without the generated base-address structures and `BASE(...)`/`DCE_BASE` definitions used by consumers.
- The code paths that actually program these registers are outside the chunk, primarily in DCN 3.0.2 resource, HUBP, DCHUBBUB, DCCG, DMCUB, IRQ, clock, and audio implementation files.
- The generator or source database for this ASIC register map is not visible here, so the authoritative reason for gaps, aliases, and block-specific base index choices remains external.
