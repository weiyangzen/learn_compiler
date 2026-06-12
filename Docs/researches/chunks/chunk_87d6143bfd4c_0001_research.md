# Chunk Research: chunk_87d6143bfd4c_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_offset.h`
Line range: 1-2703

## Scope

This chunk is the opening slice of the generated DCN 3.1.4 register-offset header. It contains the AMD MIT-style license, opens the `_dcn_3_1_4_OFFSET_HEADER` include guard, and defines C preprocessor constants for DCN 3.1.4 display-core register offsets plus companion `*_BASE_IDX` segment selectors.

The range is data-only preprocessor content. It contains no structs, enums, functions, inline helpers, or executable statements. Visible address blocks cover HDA/Azalia indexed and display-space registers, legacy VGA indexed/data aliases, DCCG clocking, DCCG/DC/DMU performance monitors, DMU/DMCU/DMCUB control and interrupts, MMHUBBUB/MCIF/writeback/VGA interface registers, and the beginning of the Azalia controller display-space block. The chunk ends at `regAZALIA_INPUT_CRC1_CONTROL1_BASE_IDX` inside `dce_dc_hda_azf0controller_dispdec`; the rest of that controller block is outside this requested range.

## APIs And Data Defined

- The public API surface is a large set of `#define` constants named mostly with `reg` or `ix` prefixes.
- `reg<REGISTER>` macros describe display register offsets or generated offset values used by MMIO address construction, for example `regDCCG_AUDIO_DTO0_PHASE`, `regDMCUB_CNTL`, `regMCIF_WB0_MCIF_WB_BUF_1_ADDR_Y`, and `regAZALIA_AUDIO_DTO`.
- `reg<REGISTER>_BASE_IDX` macros select the generated base segment used by address-construction macros. In this range the visible base-index values are `0`, `1`, and `2`; most DCCG/DMU/MMHUBBUB/HDA display-space registers use base index `2`, legacy VGA display-space registers use base index `1`, and early controller/page aliases use base index `0`.
- `ix<REGISTER>` macros define indexed-register IDs for VGA, Azalia codec verbs/responses, stream-index windows, endpoint-index windows, sink info, descriptors, and CRC result windows. These indexed macros do not have `*_BASE_IDX` companions because they are offsets within an indirect index/data aperture rather than direct display-space MMIO addresses.
- Lines 1-2703 contain 2,337 `#define` directives: 633 visible `*_BASE_IDX` macros, 1,703 visible register/index constants, and the include-guard macro.
- Several names intentionally share numeric values. Examples include HDA CORB/RIRB status/control/size aliases, immediate-command data/index views, and legacy VGA aliases such as `regCRTC8_IDX`/`regCRTC8_DATA`, `regATTRDW`/`regATTRX`/`regATTRDR`, and `regGENMO_WT`/`regGENS0`/`regGENENB`.

Major visible register families include:

- HDA/Azalia controller and codec index spaces: CORB/RIRB pointers and DMA addresses, immediate command/response windows, sink description fields, input/output CRC result channels, stream latency counters, output endpoint registers 0-7, input endpoint registers 0-7, descriptor entries, root codec parameters, and F2 codec endpoint/input-endpoint controls.
- Legacy VGA and MMHUBBUB VGA access: sequencer, CRTC, graphics, attribute indexed registers, VGA memory page registers, render/sequencer/mode/memory controls, DAC/index/data aliases, per-display VGA controls, VGA source selection, and VGA interface split/control registers.
- DCCG clocking: PHY PLL pixel-rate resync controls, DP/DTB/DSC/DPP/HDMI DTO phase/modulo/parameter registers, DISPCLK/DPPCLK/DPREFCLK/SOCCLK/SYMCLK gate controls, VSYNC latch/counter registers, audio DTO source/phase/module registers, soft reset, and Dentist DISPCLK control.
- DC and DCCG performance monitors: `regDC_PERFMON0_*`, `regDC_PERFMON1_*`, `regDC_PERFMON2_*`, `regDC_PERFMON3_*`, and `regDC_PERFMON4_*` with repeated counter-control/state/value shapes.
- DMU/DMCU/DMCUB: power-gating domain controls, DMCU firmware/RAM access, interrupt status/mask/select registers, master/slave communication registers, secure RBBMIF, RBBMIF timeout/status registers, DMCUB memory regions, inbox/outbox, GPINT, scratch, timer, diagnostic, and fault-address/status registers.
- Interrupt routing: GPU timer snapshot positions, `regDISP_INTERRUPT_STATUS` continuation registers through `CONTINUE25`, and destination registers for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP, MPC, OPP, OPTC/OTG, DIG/DIO/DCIO, HPD, AZ, AUX, DSC, and HPO.
- MMHUBBUB/MCIF/writeback: MCIF writeback buffer manager and buffer-address/size/watermark registers for WB0, outstanding counters, MMHUBBUB memory power/clock/reset/status controls, warmup/client-unit registers, VGAIF controls, and MMHUBBUB performance monitor 3.
- HDA display-space stream/endpoint aperture registers: stream index/data pairs for streams 0-7, endpoint index/data pairs for output endpoints 0-7, `regAZ_CLOCK_CNTL`, Azalia performance monitor 4, and the first part of the Azalia controller block.

## Control Flow

There is no runtime control flow in this chunk. It is a generated register map consumed by C code through macro expansion.

The typical consuming flow is:

1. A DCN 3.1.4 implementation file includes `dcn_3_1_4_offset.h` and the matching `dcn_3_1_4_sh_mask.h`.
2. Register-list macros paste symbolic register names into `reg<name>` and `reg<name>_BASE_IDX`.
3. Helper macros combine the selected base segment with the offset, commonly as `BASE(reg<name>_BASE_IDX) + reg<name>`.
4. The computed addresses are stored in register tables or used by MMIO read/write/update helpers.

This chunk affects runtime behavior indirectly. Incorrect constants can route display initialization, clock programming, interrupt handling, DMUB/DMCUB service access, memory hub setup, writeback, VGA compatibility paths, or Azalia audio programming to the wrong hardware register.

## State And Data Effects

- The chunk has no mutable C state and performs no reads or writes by itself.
- Its constants are compile-time data used to derive hardware MMIO or indirect-index addresses.
- Hardware state reached through consumers includes DCCG clocks and DTOs, DMU/DMCU/DMCUB firmware/control paths, interrupt status and destinations, MMHUBBUB memory and writeback state, VGA compatibility state, HDA/Azalia audio stream/endpoint/controller state, and DC performance counters.
- `*_BASE_IDX` values are part of the address contract. The same numeric offset can target a different hardware segment if paired with a different base index.
- The `ix*` values are state only when paired with the correct index/data aperture; using an endpoint index constant with a stream or controller aperture would address the wrong indirect register.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` includes this header with `dcn_3_1_4_sh_mask.h` and defines `BASE(seg)` from DCN segment constants before expanding register-list macros such as `SR`, `SRI`, and `SRII`.
- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn314.c` includes this header and builds DMUB register addresses with `REG_OFFSET_EXP(reg_name) (BASE(reg##reg_name##_BASE_IDX) + reg##reg_name)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn314/irq_service_dcn314.c` includes this header and uses `SRI`/`SRI_DMUB` macro expansion to populate interrupt enable/ack register addresses.
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_smu.c` uses the same token-paste address construction pattern for generated register names in the DCN314 clock/SMU path.
- The matching field-definition dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`; this offset header does not define bit shifts or masks.
- Absolute address construction depends on generated base segment macros such as `DCN_BASE__INST0_SEG*` in each consumer and helper macros from AMD display register infrastructure.

## Risks And Invariants

- Numeric fidelity is the central invariant. Changing a single offset or base index can silently redirect MMIO access while preserving compilation.
- Offset macros and `*_BASE_IDX` macros must stay paired for token-pasting consumers. This requested chunk ends after a complete pair for `regAZALIA_INPUT_CRC1_CONTROL1`, but it cuts the larger `dce_dc_hda_azf0controller_dispdec` address block in the middle.
- `regGENENB` is a visible legacy VGA alias without a visible `regGENENB_BASE_IDX` partner in this chunk; validators must treat it as a generated exception rather than assuming every `reg*` alias has a base-index macro.
- Duplicate numeric offsets are not automatically errors. Many HDA and VGA symbols are semantic aliases for different views of the same command/status, indexed/data, or compatibility register.
- Instance prefixes encode hardware topology. Confusing stream, endpoint, input-endpoint, perfmon, writeback, or controller instance numbers can compile but program the wrong unit.
- `reg*` and `ix*` namespaces must not be mixed. `reg*` values are used with direct MMIO base segments, while `ix*` values are indirect register indices.
- The include guard opens in this chunk and closes much later in the full file, so lines 1-2703 are not a standalone complete header.
- Manual edits are high risk because this is generated hardware-contract data. Regeneration from the authoritative register database is safer than hand edits unless a downstream patch documents a precise hardware correction.

## Unresolved Cross-Chunk References

- The remainder of `dcn_3_1_4_offset.h` after line 2703 contains the rest of `dce_dc_hda_azf0controller_dispdec`, including later input/output CRC result controls, wall-clock/FIFO/stream/controller registers, additional display blocks, and the closing `#endif`.
- Field-level meanings for all visible registers require `dcn_3_1_4_sh_mask.h`, which is outside this chunk.
- Absolute MMIO addresses require the consumer-specific `DCN_BASE__INST0_SEG*` definitions and `BASE(...)` macro context.
- Runtime behavior is implemented outside this header in DCN314 resource, DMUB, IRQ, clock/SMU, DCCG, DMCUB, MMHUBBUB/writeback, audio, and VGA paths; this chunk only supplies register-address inputs.
- The generator source or hardware register database that explains gaps, aliases, base-index choices, and block ordering is not visible in this chunk.
