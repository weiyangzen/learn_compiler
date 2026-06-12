# Chunk Research: chunk_7ddd84e0974b_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_sh_mask.h`
Line range: 46536-48853

## Scope

This chunk is a middle slice of the generated DCN 3.5.1 shift/mask header for AMD display hardware registers. It is data-only C preprocessor content: no functions, structs, enums, includes, conditionals, or executable statements are visible in this range.

The range starts inside the Azalia controller field table at `AZCONTROLLER1_CORB_SIZE__CORB_SIZE_CAPABILITY_MASK`, then covers HDA/Azalia global/controller fields, display interrupt fields, DCCG/DMU/DMCUB clock and power fields, DCPG domain 22-25 power-gating fields, DCHUBBUB arbitration and SDPIF security fields, HUBP/HUBPREQ/HUBPRET instance fields for planes 0-3, DPP_TOP/MPCC movable color-management fields, a large MPCC_MCM0 color-management block, and the beginning of MPCC_MCM1 shaper RAMA fields. The chunk ends after `MPCC_MCM1_MPCC_MCM_SHAPER_RAMA_REGION_16_17__...REGION17_NUM_SEGMENTS_MASK`, while the MPCC_MCM1 register family continues in later chunks.

## APIs And Data Defined

- The public API surface is a set of `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The chunk contains 2,219 visible `#define` lines: 1,109 shift definitions and 1,110 mask definitions. The extra mask is expected because the requested range starts on a mask line whose matching shift line is before this chunk.
- Each `__SHIFT` macro gives the bit offset for a register field; each `_MASK` macro gives the pre-shifted mask literal for the same field.
- These macros are paired with the same-ASIC offset header `dcn_3_5_1_offset.h`; offsets identify register addresses and this file identifies fields inside those registers.
- The visible macro families include:
  - HDA/Azalia controller and endpoint fields: `AZCONTROLLER1_*`, generic `GLOBAL_*`, `INTERRUPT_CONTROL`, `INTERRUPT_STATUS`, `STREAM_SYNCHRONIZATION`, `CORB_*`, `RIRB_*`, immediate command/response fields, and DMA position buffer fields.
  - DCCG and clock-control fields: `DCE_VERSION`, `DCCG_GATE_DISABLE_CNTL2/5/6`, `SYMCLK*`, `PHY*SYMCLK_CLOCK_CNTL`, `DSCCLK_DTO_CTRL`, `DPPCLK_CTRL`, and `SYMCLK_PSP_CNTL`.
  - DMU/DMCUB fields: `DMU_CLK_CNTL`, `DMCUB_SMU_INTERRUPT_CNTL`, `DMCUB_INTERRUPT_STATUS`, `DMCUB_SEC_CNTL`, `DMCUB_SCRATCH16` through `DMCUB_SCRATCH23`, `DMCUB_RBBMIF_SEC_CNTL`, `DMCUB_REGION3_TMR_AXI_SPACE`, and LONO clock/power-control fields.
  - Display interrupt and DCPG fields: `DISP_INTERRUPT_STATUS_CONTINUE23/25`, `DCPG_INTERRUPT_DEST2`, domain 22-25 `PG_CONFIG`/`PG_STATUS`, and `DCPG_INTERRUPT_STATUS_3`/`DCPG_INTERRUPT_CONTROL_2/3`.
  - DCHUBBUB/SDPIF fields: QoS and pstate controls, USR retraining watermarks A-D, MALL control/status, host VM controls, SDPIF security/no-allocate fields, and request-rate limiting.
  - HUBP/HUBPREQ/HUBPRET instance fields for visible instances 0-3: HUBP clock gating, VM page config, MALL config/sub-VP/status, debug, UCLK pstate force, status registers, and read-line maximum fields.
  - DPP and MPCC fields: `DPP_TOP0` through `DPP_TOP3` fine-grain clock-gating repeat disable, `MPCC0` through `MPCC3` movable color-management location controls, and MPCC_MCM0/1 shaper, 3DLUT, 1DLUT, RAMA/RAMB, and memory power fields.

## Control Flow

There is no runtime control flow in the chunk. The macros influence consuming code through compile-time token-pasting and register-field helper macros.

Typical consuming flow is:

1. DCN 3.5.1 source includes `dcn_3_5_1_offset.h` and this `dcn_3_5_1_sh_mask.h`.
2. Register tables or helper macros paste a register/field name into the corresponding `__SHIFT` and `_MASK` constants.
3. MMIO update helpers combine an offset, a mask, a shift, and a field value to read-modify-write a hardware register.
4. Hardware state changes in the display controller, audio controller, hubbub, hubp, mpcc, or firmware block according to the target register.

The visible file does not decide branches, loops, ordering, or error handling; those choices are in consumers such as resource setup, IRQ service, DMCUB support, hubbub, hubp, dpp, mpc/mpcc, clock, and audio paths.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants are compile-time data that shape later register accesses. A wrong mask or shift can cause consumers to write the wrong field while still targeting the correct register offset.
- Affected hardware state visible from names includes Azalia CORB/RIRB/DMA/immediate-command state, global audio controller interrupts, stream interrupts/synchronization, DCCG root clock gating, PHY/SYMCLK source selection, DPPCLK/DSCCLK enables, DMU/DMCUB messaging and security state, DCPG power-gating state for domains 22-25, DCHUBBUB pstate/USR/MALL/SDPIF behavior, HUBP MALL and request-status state for instances 0-3, DPP fine-grain clock gating, and MPCC color-management LUT/shaper/memory-power state.
- Many fields are one-bit flags, but several are multi-bit packed fields, for example DMCUB SMU message fields, DCHUBBUB watermarks, SDPIF per-pipe security nibbles, HUBPREQ status bit groups, MPCC 3DLUT data/index/control fields, and MPCC shaper/1DLUT region tables.
- Repeated instance blocks encode regular state layout across pipes or MPCC instances. Copying values between instances is only safe when the generated macro names and masks match the intended hardware instance.

## Dependencies

- Direct users include `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn351.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn351/irq_service_dcn351.c`, and `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn351/dcn351_resource.c`, all of which include `dcn/dcn_3_5_1_sh_mask.h`.
- The matching register-offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_1_offset.h`; this chunk only defines field positions and masks, not register addresses.
- Consumers depend on AMD display register macros and helpers that expect this exact naming convention, including token-pasted register field lists and read/write/update helpers in the DC, DMUB, IRQ, HUBP, DPP, MPC/MPCC, DCCG, DCHUBBUB, and audio code.
- Neighbor generated headers such as `dcn_3_5_0_sh_mask.h`, `dcn_3_6_0_sh_mask.h`, and later DCN 4.x headers contain related macro families, but this file is the ASIC-specific contract for DCN 3.5.1.

## Risks And Invariants

- Exact generated-register fidelity is the main invariant. A single changed bit mask, shift, suffix, instance number, or register prefix can compile cleanly but program the wrong hardware field.
- Shift/mask pairs must remain aligned. The chunk-local count has one more mask than shift because line 46536 starts after the matching `AZCONTROLLER1_CORB_SIZE` shift; cross-chunk validators must account for that boundary.
- Token-pasting consumers require exact macro names. Renaming `...__FIELD__SHIFT` or `...__FIELD_MASK` breaks consumers even if the numeric value is unchanged.
- Multi-bit masks must match their shifts. Several fields span nibbles, 10-18 bit value ranges, or high-word fields; incorrect masks may leak writes into adjacent flags.
- Repeated HUBP/HUBPREQ/HUBPRET blocks for instances 0-3 and MPCC/MPCC_MCM blocks for instances 0-1 are easy to miscompare. Similar-looking masks are not evidence that the fields are interchangeable across ASIC revisions.
- The MPCC_MCM region tables are dense and repetitive: RAMA/RAMB shaper and 1DLUT regions pack two region definitions per register with offset fields at bits 0 and 16 and segment-count fields at bits 12 and 28. Off-by-one region numbering would corrupt LUT programming.
- This generated header should not be manually reformatted in ways that disturb macro names, line continuations, numeric suffixes such as `L`, or nearby generated ordering.

## Unresolved Cross-Chunk References

- The matching shift for `AZCONTROLLER1_CORB_SIZE__CORB_SIZE_CAPABILITY_MASK` is before line 46536.
- The MPCC_MCM1 block continues after line 48853 with additional shaper RAMA regions and likely later RAMB/3DLUT/1DLUT/memory-power definitions.
- The file-level include guard, earlier register families, later register families, and closing `#endif` are outside this chunk.
- Field semantics beyond names and bit positions require the hardware register specification or generated source database, which is not present in this slice.
- Register addresses and base-index information are outside this chunk in `dcn_3_5_1_offset.h`.
- The actual programming order, locking, polling, IRQ handling, and firmware interactions are in consuming `.c` and `.h` files, not in this macro-only range.
