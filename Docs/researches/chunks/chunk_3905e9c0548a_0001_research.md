# Chunk Research: chunk_3905e9c0548a_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_offset.h`
Line range: 1-2653

## Scope

This chunk is the opening slice of the generated DCN 3.6.0 register-offset header. It contains the AMD MIT license, opens the `_dcn_3_6_0_OFFSET_HEADER` include guard, and defines C preprocessor constants for display-core register offsets plus companion `*_BASE_IDX` selectors.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible address blocks cover HDA/Azalia controller and endpoint aliases, DCCG clocking, DC perfmon blocks, DMU/DMCUB, display writeback, MCIF/MMHUBBUB, HDA streams and codec endpoint windows, DCHUBBUB/SDPIF/return-path/VM request registers, and HUBP0 plus the beginning of HUBP1. The chunk ends after `regHUBP1_HUBP_MEASURE_WIN_CTRL_DCFCLK_BASE_IDX`; the next source lines continue the same `dce_dc_dcbubp1_dispdec_hubp_dispdec` block with `regHUBP1_HUBP_MEASURE_WIN_CTRL_DPPCLK` and related symbols.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named with the `reg` prefix, for example `regDCCG_AUDIO_DTO0_PHASE`, `regDMCUB_CNTL`, `regDCHUBBUB_GLOBAL_TIMER_CNTL`, `regHUBP0_DCHUBP_CNTL`, and `regHUBPREQ0_DCSURF_PRIMARY_SURFACE_ADDRESS`.
- `reg<REGISTER>` constants hold generated register offsets. `reg<REGISTER>_BASE_IDX` constants select the base segment used by token-pasting register construction macros.
- Lines 1-2653 contain 2,367 `#define` directives: one include-guard define plus 1,183 offset-style register macros and 1,183 visible `*_BASE_IDX` macros.
- Base-index values visible in this chunk are `0`, `1`, `2`, and `3`. Most DC display blocks use base index `2`; early HDA/Azalia aliases at base address `0x1300000` use base index `3`; some Azalia alias windows use `0` or `1`; DCCG clocking uses both `1` and `2` depending on the generated register group.
- Several register names intentionally share offsets. Examples include HDA command/status views such as `regGLOBAL_CAPABILITIES`, `regMINOR_VERSION`, and `regMAJOR_VERSION` at `0x4b7000`, CORB/RIRB fields sharing controller offsets, and endpoint aliases mapped onto immediate command interface registers.

Major visible register families include:

- HDA/Azalia controller aliases: global capability/control/status, CORB/RIRB pointers, immediate command/response registers, DMA position registers, wall-clock aliases, endpoint command windows, stream index/data pairs 0-15, codec root parameters, endpoint/input-endpoint index/data pairs 0-7, CRC controls, audio DTO, and Azalia memory power controls.
- DCCG clocking: DISPCLK/DPPCLK/DSCCLK/DTBCLK DTO controls, DP DTO phase/modulo registers, PHY pixel-rate resync, HDMI and symbol-clock controls, gate-disable registers, soft reset, VSYNC latch/counter registers, audio DTO source/phase/module registers, and DCCG perfmon blocks 0 and 1.
- DMU/DMCUB and power control: FGSEC/RBBMIF controls, DMU perfmon, interrupt handling controller registers, misc clock/power controls, DC power-gating domain config/status registers, DMCUB memory regions, code windows, interrupts, inbox/outbox, scratch registers, timers, GPINT, security/memory controls, and fault/status addresses.
- Display writeback and MMHUBBUB/MCIF: DWB top and DWBCP registers, MCIF writeback buffer manager controls/status, buffer addresses/sizes/resolutions, arbitration, watermarks, warmup, VMID/security, memory power/clock/reset, and MMHUBBUB perfmon block 4.
- DCHUBBUB and VM: arbitration/watermark controls for A-D watermark sets, host VM and MALL controls, global timer, surface-check addresses, VTG controls, soft reset/clock/status/timeout registers, SDPIF aperture and security controls, return-path DCC/CRC/compbuf/debug registers, and VM context page-table groups.
- HUBP instance 0: HUBP0 surface/viewport/request-size/control/clock/MALL/debug registers, HUBPREQ0 surface pitch/address/meta/flip/in-use/TTU/QoS/VM aperture/prefetch/vblank/flip/nominal delivery registers, HUBPRET0 read-line and interrupt registers, cursor0 registers, and HUBP perfmon block 7.
- HUBP instance 1 start: the chunk includes the first part of the HUBP1 hubp register group through `regHUBP1_HUBP_MEASURE_WIN_CTRL_DCFCLK_BASE_IDX`.

## Control Flow

There is no runtime control flow in this chunk. These constants are consumed through macro expansion by DCN 3.6 source files.

The typical consuming flow is:

1. A DCN 3.6 implementation file includes `dcn_3_6_0_offset.h` with the matching `dcn_3_6_0_sh_mask.h`.
2. Register-list macros paste a symbolic register name into `reg<name>` and `reg<name>_BASE_IDX`.
3. Helper macros compute an address with patterns such as `BASE(reg<name>_BASE_IDX) + reg<name>`, where `BASE` resolves through `ctx->dcn_reg_offsets`.
4. The computed addresses are stored in per-block register tables or used by MMIO helper paths.

This chunk affects runtime behavior indirectly. A wrong value can route later display initialization, DMUB service setup, interrupt configuration, memory hub programming, surface/VM setup, cursor programming, audio setup, or performance-counter access to the wrong hardware register.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants are compile-time data used to derive MMIO addresses for hardware state.
- Hardware state reached through consumers includes display clocks and DTOs, DMU/DMCUB firmware and mailbox state, DC power-gating controls, DWB/MCIF buffers, MMHUBBUB warmup and power controls, Azalia audio, DCHUBBUB arbitration and VM translation, HUBP surface addresses and flip state, cursor state, and DC performance counters.
- The `*_BASE_IDX` values are part of the address contract. Reusing the right offset with the wrong base index can still compile while targeting a different register aperture.
- Naming is part of the API: token-pasting consumers depend on exact `reg` prefix, block prefix, instance number, register name, and `_BASE_IDX` suffix.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c` includes this header and uses helper macros such as `SR`, `SRI`, `SRI_ARR`, and `SRII` to initialize DCN 3.6 register tables from `ctx->dcn_reg_offsets`.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c` includes this header and builds DMUB register offsets with `REG_OFFSET_EXP(reg_name)`, using `BASE(reg##reg_name##_BASE_IDX) + reg##reg_name`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c` includes this header for interrupt register construction, including HUBPREQ page-flip registers and DMCUB outbox interrupt registers.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`; this chunk only supplies offsets and base selectors, not field masks or shifts.
- Absolute MMIO address construction depends on `ctx->dcn_reg_offsets`, local `BASE(...)` helpers, and AMD display register helpers from surrounding DC/DMUB infrastructure.
- Neighbor DCN offset headers provide comparison points, but this file is the DCN 3.6.0 register contract used by the visible DCN 3.6 code paths.

## Risks And Invariants

- Numeric fidelity is the central invariant. Any changed offset or base index can silently redirect MMIO while preserving compilation.
- Offset macros and `*_BASE_IDX` macros must remain paired for token-pasting users. This particular chunk has balanced visible register offset/base pairs, but the final address block itself continues into the next chunk.
- Duplicate offsets are not automatically defects. HDA/Azalia command, status, and endpoint views intentionally alias multiple symbolic names onto the same offset.
- Instance prefixes encode hardware topology. Confusing `AZCONTROLLER0` with `AZCONTROLLER1`, stream or endpoint numbers, `DC_PERFMON` instances, VM context numbers, `HUBP0` with `HUBP1`, or `HUBP` with `HUBPREQ` can compile but address the wrong unit.
- Some address blocks have nonzero generated base addresses such as `0x1300000`, `0xca20`, `0xd48`, `0xde8`, `0x1534`, and `0x1a74`; these comments help identify generated block placement but do not replace the `*_BASE_IDX` selector used by code.
- The include guard opens in this chunk and closes much later in the full file, so lines 1-2653 are not a standalone complete header.
- Manual edits are high risk because this is a generated register map. Regeneration from the authoritative ASIC register database is safer unless a hardware erratum explicitly requires a local override.

## Unresolved Cross-Chunk References

- The remainder of `dcn_3_6_0_offset.h` after line 2653 contains the rest of the HUBP1 hubp block, HUBPREQ1/HUBPRET1/cursor/perfmon blocks, later HUBP instances, additional display blocks, and the closing `#endif`.
- Field-level meaning for visible registers requires `dcn_3_6_0_sh_mask.h`, which is outside this chunk.
- Absolute addresses cannot be resolved from this chunk alone because the base segment table in `ctx->dcn_reg_offsets` and each consumer's `BASE(...)` context are external.
- Runtime behavior is implemented outside this header in DCN resource, DMUB, IRQ, HUBP, DCHUBBUB, DCCG, DMCUB, writeback, audio, VM, and register-helper code.
- The generator or hardware register database that explains gaps, aliases, base-index choices, and block ordering is not present in this source chunk.
