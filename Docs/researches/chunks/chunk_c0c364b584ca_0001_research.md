# Chunk Research: chunk_c0c364b584ca_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_offset.h`  
Line range: 1-2739

## Scope

This chunk is the opening slice of the generated AMD DCN 3.5.0 register-offset header. It contains the MIT license, opens the `_dcn_3_5_0_OFFSET_HEADER` include guard, and defines preprocessor constants for display/audio register offsets, indirect-index values, and companion `*_BASE_IDX` selectors.

The range is data-only preprocessor content. It contains no C functions, structs, enums, inline helpers, or runtime statements. Visible address blocks cover HDA/Azalia controller, stream, endpoint, codec, and display-decoder aliases; DCCG clocking and perfmon blocks; DMU/DMCUB/IHC/FGSEC/RBBMIF blocks; MMHUBBUB/MCIF writeback blocks; and the beginning of DCHUBBUB SDPIF and return-path registers. The chunk ends mid-block at `regDCHUBBUB_DCC_STAT2`, before its `regDCHUBBUB_DCC_STAT2_BASE_IDX` on the next line.

## APIs And Data Defined

- The public API surface is a set of `#define` constants used by token-pasting register-table macros in DCN 3.5 code.
- `reg<REGISTER>` constants provide MMIO register offsets, while `reg<REGISTER>_BASE_IDX` constants select the base segment used by address-construction helpers.
- `ix<NAME>` constants provide indirect-register indices for Azalia sink info, CRC result, stream, endpoint, codec root, codec endpoint, and input-endpoint indexed views.
- Lines 1-2739 contain 2,328 `#define` directives: 657 `reg*` offset macros, 656 `*_BASE_IDX` macros, 1,014 `ix*` indirect-index macros, and the include-guard definition. The visible `reg*`/base-index mismatch is caused by the chunk ending after `regDCHUBBUB_DCC_STAT2` and before its base-index partner.
- Base-index values visible here are mostly `2` for display/DC blocks and `3` for the early Azalia controller aliases rooted at base address `0x1300000`. Indirect `ix*` entries do not have `*_BASE_IDX` partners in this header slice.
- Several symbolic names intentionally share the same offset. HDA/Azalia command/status fields, immediate command/data/index views, stream payload capability aliases, and endpoint/control views map multiple names onto the same register location.

Major visible register families include:

- HDA/Azalia controller: global capabilities, version, payload capability, global control/status, wake/status, interrupts, wall clock, CORB/RIRB DMA and pointer registers, immediate command/response interfaces, DMA position, and wall-clock alias registers.
- Azalia indirect tables: sink description and port identity, input/output CRC result channels, stream FIFO/latency counters for streams 0-15, endpoint converter/pin/control state for endpoints 0-7, input endpoint controls, and codec root/function/endpoint descriptors.
- Display-decoder HDA aliases: stream index/data pairs for streams 0-15, endpoint and input-endpoint index/data pairs, AZ controller/root registers, audio DTO/clock/power controls, and AZ perfmon registers.
- DCCG: display/DPP/DSC/reference clock control, DTO phase/modulo controls, DP/HDMI/symbol clock controls, soft reset, gate-disable controls, FIFO error status, global FEC-ready control, DCCG status, and two DCCG perfmon blocks.
- DMU/DMCUB/IHC: DC power-gating controls, DMU/ABM controls, DMCUB control/status/region/window/inbox/outbox/timer/scratch/diagnostic registers, interrupt status/mask/select/ack/state registers, firmware security and RBBMIF controls.
- MMHUBBUB/MCIF/DCHUBBUB: MCIF writeback memory controls and watermarks, MMHUBBUB clock/reset/debug/perfmon controls, DCHUBBUB SDPIF security/aperture/rate-limit/memory-power registers, and the start of DCHUBBUB return-path memory-power, CRC, and DCC-stat registers.

## Control Flow

There is no runtime control flow in this chunk. It affects execution only through macro expansion in consumers:

1. A DCN 3.5 implementation includes this offset header with the matching `dcn_3_5_0_sh_mask.h`.
2. Register-list macros paste symbolic names into `reg<name>` and `reg<name>_BASE_IDX`.
3. Helpers such as `BASE(reg<name>_BASE_IDX) + reg<name>` combine the selected base segment from `ctx->dcn_reg_offsets` with the generated offset.
4. The resulting addresses populate register tables or IRQ/DMUB register descriptors used by MMIO read, write, update, and field-access helpers.

Incorrect constants in this chunk can therefore redirect later initialization, clock programming, interrupt setup, DMUB/DMCUB service access, display audio setup, MMHUBBUB writeback programming, or DCHUBBUB VM/return-path access to the wrong hardware register while still compiling cleanly.

## State And Data Effects

- The chunk has no mutable program state and performs no reads or writes by itself.
- Its constants are compile-time data used to derive addresses for mutable hardware state.
- Hardware state reached by consumers includes audio stream/endpoint state, clock and DTO state, DC power-gating state, DMCUB firmware/mailbox/interrupt state, MMHUBBUB writeback memory state, DCHUBBUB SDPIF/VM aperture state, return-path CRC/DCC statistics, and DC performance counters.
- `*_BASE_IDX` values are part of the address contract. The same numeric register offset can refer to a different physical register when paired with a different base segment.
- The `ix*` constants are indices into indirect register windows rather than direct MMIO offsets, so consumers must use the correct index/data access path.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn35.c` includes this header and `dcn_3_5_0_sh_mask.h`; `dmub_srv_dcn35_regs_init()` uses `REG_OFFSET_EXP(reg_name) BASE(reg##reg_name##_BASE_IDX) + reg##reg_name` to populate `dmub_srv_dcn35_regs`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c` includes this header with `reg_helper.h`; its `SR`, `SRI`, array, audio, hubbub, DCCG, power, and hardware-sequencer register-list macros consume the `reg*` and `*_BASE_IDX` names.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn35/irq_service_dcn35.c` includes this header and the matching mask header for DCN 3.5 IRQ register descriptors, including DMCUB outbox interrupt registers.
- The matching bitfield dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`; this offset header does not define field shifts or masks.
- Absolute address construction depends on `ctx->dcn_reg_offsets[]`, local `BASE(...)`/`BASE_INNER(...)` macros, and AMD display register helpers such as `REG_GET`, `REG_SET`, `REG_UPDATE`, `FD_MASK`, and `FD_SHIFT`.
- Neighbor DCN revisions, especially `dcn_3_5_1_offset.h`, are external comparison points for generated register-map evolution but are not substitutes for this DCN 3.5.0 contract.

## Risks And Invariants

- Numeric fidelity is the core invariant. A one-value offset or base-index change can silently retarget MMIO access.
- Every direct `reg*` offset intended for token-pasting access normally needs a matching `reg*_BASE_IDX`; this chunk has a boundary exception because line 2739 defines `regDCHUBBUB_DCC_STAT2` and line 2740, outside the requested range, defines its base index.
- Duplicate offsets are not automatically errors. Many visible aliases represent different semantic views of the same HDA/Azalia register address or indexed register window.
- `ix*` indirect indices and `reg*` direct offsets must not be mixed. Treating an indirect index as an MMIO offset would address the wrong register path.
- Instance numbers encode hardware topology. Confusing stream, endpoint, input-endpoint, perfmon, or DCHUBBUB block names can compile but target the wrong unit.
- The include guard opens in this chunk and closes near the end of the full 15,279-line file, so lines 1-2739 are not a standalone complete header.
- This file appears generated; manual edits are brittle and can be overwritten by regeneration from AMD's register database or by syncing neighboring generated headers.

## Unresolved Cross-Chunk References

- The rest of `dcn_3_5_0_offset.h` after line 2739 contains the missing `regDCHUBBUB_DCC_STAT2_BASE_IDX`, the remainder of the DCHUBBUB return path, DCHUBBUB core and VM request blocks, HUBP/HUBPREQ/HUBPRET/cursor blocks, DPP/OPP/OPTC/DIO/DCIO/DSC/HPO/MPC/ABM/DLPC/DPIA blocks, and the closing `#endif`.
- Field-level semantics require `dcn_3_5_0_sh_mask.h`, which is outside this chunk.
- Runtime behavior is implemented in DCN 3.5 resource, IRQ, DMUB, DCCG, DCHUBBUB, MMHUBBUB, audio, and hardware-sequencer code; this chunk only supplies register-address inputs.
- The generator source or hardware register database explaining address-block ordering, aliasing, base-index selection, and gaps is not visible in this chunk.
