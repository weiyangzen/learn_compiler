# Chunk Research: chunk_cb1ae34a41b2_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_offset.h`
Line range: 1-2663

## Scope

This chunk is the opening slice of the generated DCN 3.1.2 register-offset header. It contains the AMD MIT-style license, opens the `_dcn_3_1_2_OFFSET_HEADER` include guard, and defines C preprocessor constants for display-core register offsets plus companion `*_BASE_IDX` segment selectors.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible address blocks cover HDA/Azalia controller and endpoint aliases, legacy VGA/MMHUBBUB access, DCCG clocking, DC perfmon blocks, DMU/DMCU/DMCUB, interrupt routing, display writeback, MMHUBBUB/MCIF, HDA stream and codec blocks, DCHUBBUB/SDPIF/return-path/VM request registers, and the beginning of HUBP0/HUBPREQ0. The chunk ends immediately after `regHUBPREQ0_VBLANK_PARAMETERS_1`; its `regHUBPREQ0_VBLANK_PARAMETERS_1_BASE_IDX` appears on the next source line outside this requested range.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named with the `reg` prefix, for example `regDCCG_AUDIO_DTO0_PHASE`, `regDMCUB_CNTL`, `regDCHUBBUB_ARB_DATA_URGENCY_WATERMARK_A`, and `regHUBPREQ0_DCSURF_PRIMARY_SURFACE_ADDRESS`.
- `reg<REGISTER>` constants hold register offsets or generated absolute-looking offsets, while `reg<REGISTER>_BASE_IDX` constants select the generated base segment used by register-address construction macros.
- Lines 1-2663 contain 2,357 `#define` directives: 1,180 offset-style macros and 1,177 visible `*_BASE_IDX` macros. The count difference is caused by the include-guard macro, the legacy `regGENENB` alias without a visible base-index partner, and the chunk ending before the base-index line for `regHUBPREQ0_VBLANK_PARAMETERS_1`.
- Base-index values visible in this chunk are mostly `2` for DC display blocks, with `0`, `1`, and `3` used by legacy or alternate address spaces. For example, early Azalia controller aliases at base address `0x1300000` use base index `3`, VGA memory page registers use base index `0`, legacy VGA indexed/data registers use base index `1`, and most DCCG/DMU/DCHUBBUB/HUBP registers use base index `2`.
- Several register names intentionally share offsets. HDA command/status views alias on the same addresses, and legacy VGA indexed/data names such as `regCRTC8_IDX`/`regCRTC8_DATA`, `regATTRDW`/`regATTRX`/`regATTRDR`, and `regGENMO_WT`/`regGENS0`/`regGENENB` map multiple symbolic names onto one register location.

Major visible register families include:

- HDA/Azalia: controller capability/control/status registers, CORB/RIRB pointers and DMA addresses, immediate command/response interfaces, wall-clock aliases, stream registers 0-15, endpoint/input-endpoint command interfaces 0-7, codec root parameters, CRC controls, and audio power/clock controls.
- VGA/MMHUBBUB: VGA memory page registers, legacy indexed/data ports, render/sequencer/mode/memory controls, VGA source selection, MCIF write-combine controls, writeback buffer manager state, buffer addresses/sizes, watermarks, warmup, memory power, and clock/reset controls.
- DCCG: DISPCLK/DPPCLK/DSCCLK/DTBCLK DTO parameters, DP DTO phase/modulo registers, PHY pixel-rate resync controls, HDMI and symbol-clock controls, soft reset, gate-disable controls, VSYNC latch/counter registers, audio DTO source/phase/module, and DCCG perfmon blocks.
- DMU/DMCU/DMCUB: microcontroller control/status, firmware/RAM access, interrupt status/mask/select registers, master/slave communication registers, power-gating domains, secure RBBMIF, RBBMIF timeout/status, DMCUB memory regions, inbox/outbox, scratch, timer, GPINT, and diagnostic/fault registers.
- Interrupt handling: GPU timer snapshot positions, `regDISP_INTERRUPT_STATUS` continuation registers through `CONTINUE25`, and destination registers for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC/OTG, DIG/DIO/DCIO, HPD, AZ, AUX, DSC, and HPO.
- DCHUBBUB and VM: arbitration/watermark controls, SDPIF aperture/location controls, return-path DCC/CRC/statistics and compbuf registers, 16 VM context page-table register groups, default/fault address registers, and DCHUBBUB perfmon block 6.
- HUBP0/HUBPREQ0 start: surface format/address/tiling, viewport dimensions, request sizing, HUBP clock/debug/measurement registers, primary/secondary luma/chroma/meta surface addresses, flip/surface-in-use state, TTU/QoS controls, VM aperture controls, destination geometry, prefetch settings, and the first VBLANK parameter register.

## Control Flow

There is no runtime control flow in this chunk. It is a generated register map consumed by C files through macro expansion.

The typical consuming flow is:

1. A DCN 3.1/3.1.2 implementation file includes `dcn_3_1_2_offset.h` and the matching `dcn_3_1_2_sh_mask.h`.
2. Register-list macros paste symbolic register names into `reg<name>` and `reg<name>_BASE_IDX`.
3. Helper macros combine the selected base segment with the offset, commonly through patterns such as `BASE(reg<name>_BASE_IDX) + reg<name>`.
4. The computed addresses are stored in register tables or passed to MMIO read/write/update helpers.

This chunk therefore affects control flow indirectly. Incorrect constants can route later initialization, interrupt setup, DMUB service access, memory hub programming, display timing, audio programming, or surface/VM setup to the wrong hardware register.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants are compile-time data used to derive MMIO addresses for hardware state.
- Hardware state reached through consumers includes display clocks and DTOs, microcontroller firmware/control paths, interrupt status and routing, writeback buffers, VGA compatibility paths, HDA/Azalia audio state, DCHUBBUB arbitration and VM translation state, DCC/DCHUBBUB return-path state, HUBP0 surface addresses and flip state, and DC performance counters.
- `*_BASE_IDX` values are part of the address contract. The same numeric offset may target a different register space if paired with the wrong base segment.
- The file's generated naming convention is part of its API. Token-pasting users depend on exact prefixes, instance numbers, and suffixes rather than on manually referenced C symbols.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes this header with `yellow_carp_offset.h` and `dcn_3_1_2_sh_mask.h` for DCN 3.1 resource/register-table setup.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn31.c` includes this header and builds DMUB register addresses using `REG_OFFSET_EXP(reg_name) (BASE(reg##reg_name##_BASE_IDX) + reg##reg_name)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn31/irq_service_dcn31.c` includes this header with the matching mask header for interrupt-source mapping and register access.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`; this chunk only provides offsets and base selectors, not bit shifts or masks.
- Absolute address construction depends on generated base macros from `yellow_carp_offset.h` and local helper macros such as `BASE(...)`, along with AMD display register helpers in `reg_helper.h` and related DC/DMUB infrastructure.
- Neighbor generated headers for other DCN revisions are external comparison points, but this file is the specific DCN 3.1.2 register contract used by the visible DCN 3.1 code paths.

## Risks And Invariants

- Numeric fidelity is the central invariant. Any changed offset or base index can silently redirect MMIO reads/writes while preserving compilation.
- Offset macros and `*_BASE_IDX` macros must remain paired for token-pasting consumers. This chunk-local range has an expected dangling pair at the final line because `regHUBPREQ0_VBLANK_PARAMETERS_1_BASE_IDX` is outside the chunk.
- `regGENENB` at line 148 is a visible legacy VGA alias without a visible local `regGENENB_BASE_IDX` partner; consumers or validators must handle this generated exception rather than assuming every alias has a pair in this range.
- Duplicate offsets are not automatically bugs. Many HDA and VGA names are semantic aliases for different views of the same indexed/data or command/status register.
- Instance and block prefixes encode hardware topology. Confusing `AZCONTROLLER0` with `AZCONTROLLER1`, stream/endpoint instance numbers, `DC_PERFMON` instances, VM context numbers, or HUBP/HUBPREQ instance prefixes can compile but address the wrong hardware unit.
- The include guard opens in this chunk and closes much later in the full file, so lines 1-2663 are not a standalone complete header.
- Manual edits are high risk because the file is generated and broad. Regenerating from the authoritative register database is safer than hand-adjusting offsets unless a downstream patch explicitly documents the hardware correction.

## Unresolved Cross-Chunk References

- The remainder of `dcn_3_1_2_offset.h` after line 2663 contains the missing `regHUBPREQ0_VBLANK_PARAMETERS_1_BASE_IDX`, the rest of HUBPREQ0, later HUBP/HUBPREQ/HUBPRET/cursor/perfmon instances, additional display blocks, and the closing `#endif`.
- Field-level semantics for all visible registers require `dcn_3_1_2_sh_mask.h`, which is outside this chunk.
- Absolute MMIO addresses require the generated base segment definitions from `yellow_carp_offset.h` and the `BASE(...)` helper context used by each consumer.
- Runtime behavior is implemented outside this header in DCN resource, DMUB, IRQ, HUBP, DCHUBBUB, DCCG, DMCUB, writeback, audio, and VM code; this chunk only supplies register-address inputs to those paths.
- The generator source or hardware register database that explains gaps, aliases, base-index differences, and block ordering is not visible in this chunk.
