# Chunk Research: chunk_41b9c2543aad_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 2454-4728

## Scope

This chunk is a generated AMD DCN 2.1 register shift/mask header segment. It contains preprocessor constants only: no functions, types, inline helpers, declarations, or executable statements. The constants describe bit positions and bit masks for DMCU, DMCUB/DPRX, display interrupt, GPU timer, and interrupt destination registers.

The range starts in the middle of the `DMCU_INTERRUPT_TO_UC_EN_MASK` block, at the domain power-down, vblank, static-screen shift definitions and the block's mask definitions. It ends in the middle of `DMU_INTERRUPT_DEST`, after only the first seven destination shift fields. The complete meaning of both boundary blocks depends on adjacent chunks.

## APIs and Data Interfaces

The visible API is a macro interface consumed by AMDGPU/DC register access code. Each register field is represented by one or both of:

- `<REGISTER>__<FIELD>__SHIFT`, giving the field's least-significant bit position.
- `<REGISTER>__<FIELD>_MASK`, giving the field's bit mask within a 32-bit register value.

All visible `#define` entries in this range follow that shift/mask pattern. The chunk contains 2,195 macro definitions grouped under comment headers that name the associated register. Major exported macro groups include:

- DMCU interrupt routing: `DMCU_INTERRUPT_TO_UC_EN_MASK`, `_1`, `_2`, `_CONTINUE`, `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL`, `_1`, `_CONTINUE`, `_CONT2`, and status/count variants.
- DMCU scratch, interrupt count, firmware checksum sample byte positions, microcontroller clock gating, and master/slave communication byte registers.
- DMCU performance-monitor interrupt status, enable, and XIRQ selection registers for DMU, DIO, DCCG, HUBP, HUBBUB, DPP, WB, OPP, OPTC, and related blocks.
- DPRX interrupt status, enable, and XIRQ selection for stream, DPHY, AUX, I2C, CPU, and timeout events.
- Display interrupt status chain registers `DISP_INTERRUPT_STATUS` through `DISP_INTERRUPT_STATUS_CONTINUE24`.
- GPU timer start/read fields for `V_UPDATE`, `VSTARTUP`, `VREADY`, `FLIP`, `V_UPDATE_NO_LOCK`, and `FLIP_AWAY`.
- Interrupt destination registers beginning with complete `DCCG_INTERRUPT_DEST` and a partial `DMU_INTERRUPT_DEST`.

These macros are not self-contained register addresses. They depend on companion address and offset headers for `dcn_2_1_0`; consumers combine the address macro with these field masks/shifts through register helper macros elsewhere in the AMD display driver.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated header layout:

1. Complete the previous chunk's `DMCU_INTERRUPT_TO_UC_EN_MASK` register block.
2. Define related DMCU interrupt enable and XIRQ selection blocks.
3. Define DMCU communication and performance-monitor status/routing blocks.
4. Define DPRX interrupt status/routing blocks.
5. Define DMCU continued interrupt status/routing blocks.
6. Enter the `dce_dc_dmu_ihc_dispdec` address block and enumerate GPU timer and display interrupt status chains.
7. Define destination-selection masks for DCCG and begin DMU destination-selection fields.

The display interrupt status chain uses explicit continuation bits, for example `DISP_INTERRUPT_STATUS__DISP_INTERRUPT_STATUS_CONTINUE_MASK` and later `DISP_INTERRUPT_STATUS_CONTINUE<N>__DISP_INTERRUPT_STATUS_CONTINUE<N+1>_MASK`. Runtime interrupt handlers outside this file must walk or test those continuation registers using the appropriate address definitions.

## State and Invariants

This header encodes hardware register layout state as compile-time constants. Important invariants visible in the chunk:

- Shift and mask values must match the ASIC register specification exactly; a one-bit error changes hardware behavior.
- Many status registers define `*_OCCURRED` and `*_CLEAR` fields at the same shift and mask, indicating write-one-clear or dual-purpose status/clear semantics.
- Several enable and XIRQ-selection registers mirror the same event set as corresponding status registers. Examples include DMCU interrupt status versus `TO_UC_EN_MASK` and `TO_UC_XIRQ_IRQ_SEL` families, and DPRX status versus DPRX enable/XIRQ selection families.
- Continuation fields use bit 31 (`0x80000000L`) to signal that later display interrupt status registers may contain additional events.
- Most register fields are single-bit events or route selectors, but byte communication registers expose four 8-bit fields and GPU timer start-position registers pack multiple 3-bit fields at four-bit intervals.
- The `DC_GPU_TIMER_START_POSITION_FLIP` and `FLIP_AWAY` blocks include D1-D8 fields, while several other timer start-position blocks include only D1-D6 fields.
- Generated naming and spelling are part of the interface, including apparent typos such as `GENERIC_I2C_DDC_READ_REUEST_INTERRUPT` and `SET_V_TOTAL_MIN_EVENT_OCCURED_INT`. Consumers may rely on those exact macro names.

## Dependencies

Direct dependencies are preprocessor-level and structural:

- This file is included by AMD display code that targets DCN 2.1 ASIC registers.
- Companion generated headers in the same `asic_reg/dcn` area provide register addresses, offsets, and possibly base index constants; this chunk provides only masks and shifts.
- Register helper macros outside this file likely use these constants with patterns such as read/modify/write, field extraction, and field composition.
- Hardware and firmware interfaces depend on the same event taxonomy: DMCU, DMCUB inbox/outbox, DPRX, DCPG power domains, DCCG, HUBP, DPP, DSC, AUX, HPD, DP training, audio endpoint, and display timing events.

The line range includes an `addressBlock: dce_dc_dmu_ihc_dispdec` comment before the GPU timer and display interrupt status families. That marks a generated grouping boundary, but not a C language scope.

## Risks

- Manual edits are high risk. These values are generated hardware ABI constants, and incorrect masks or shifts can route interrupts incorrectly, fail to clear status bits, or write unintended fields.
- Boundary interpretation is risky because the chunk begins and ends inside register blocks. A merged report should reconcile the missing beginning of `DMCU_INTERRUPT_TO_UC_EN_MASK` and the remaining `DMU_INTERRUPT_DEST` fields.
- Apparent duplicate shifts are intentional in status/clear pairs. Deduplication or "cleanup" would break the semantic mapping.
- Apparent spelling errors in macro names may be generated from register specs and are API-stable for consumers. Renaming them would break builds.
- Display continuation chains are easy to misuse: ignoring the bit-31 continuation fields would make downstream interrupts invisible.
- Some event families include more instances than older code might expect, such as HUBP/DPP indices through 7, DCPG domains through at least 21, display continuations through 24, and DSC/DMCUB events near the end of this range.

## Unresolved Cross-Chunk References

- Lines before 2454 contain the start of `DMCU_INTERRUPT_TO_UC_EN_MASK`, including ABM, MCP, static-screen, external software, and power-up shift fields. This chunk only completes later shifts and the masks.
- Lines after 4728 contain the rest of `DMU_INTERRUPT_DEST`, including additional DMCUB inbox/outbox, perfmon, ABM, GPINT, undefined-address fault, timeout, DMCU internal, SCP destination shifts, and masks.
- `DCPG_INTERRUPT_DEST` begins after the visible range and should be covered by the next chunk.
- Register address definitions and actual call sites that consume these macros are outside this chunk, so runtime interrupt handling behavior is inferred from field names rather than directly visible code.
