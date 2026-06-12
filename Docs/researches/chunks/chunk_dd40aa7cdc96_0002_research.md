# Chunk Research: chunk_dd40aa7cdc96_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_3_sh_mask.h`
Line range: 2409-4721

## Scope And Role

This chunk is part of AMD DCN 3.0.3's generated register shift/mask header. It contains preprocessor-only register field metadata: each hardware field is exported as a `#define` ending in `__SHIFT` or `_MASK`. There are no C functions, structs, enums, loops, or runtime branches in this range. The practical API is the set of macro names consumed by register access helpers such as `FD_MASK`, `FD_SHIFT`, and direct register table initializers in DCN 3.0.3 display code.

The chunk contributes 2,188 `#define` entries across two address blocks:

- `dce_dc_dmu_ihc_dispdec`, covering display interrupt status chains, interrupt destination routing, and GPU timer latch/read fields.
- `dce_dc_dmu_dmcub_dispdec`, covering DMCUB region address windows and DMCUB interrupt enable/ack/status fields.

## APIs And Register Surfaces

The public surface is compile-time constants with a consistent naming contract:

- `<REGISTER>__<FIELD>__SHIFT` gives the low bit position of a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in a 32-bit register value.
- Most one-bit interrupt fields have matching shift and mask values; packed multi-bit timer/address fields use wider masks.

Important groups in this chunk:

- Lines 2409-2463 continue DMCU interrupt routing/status definitions for DCIO DPCS TXD through TXG and include full `DMCU_INTERRUPT_STATUS_2` and `DMCU_INTERRUPT_TO_UC_EN_MASK_2` TXA-TXG field masks. These map DCIO DPCS TX interrupts to uC/XIRQ selection, occurrence/clear bits, and uC enable bits.
- Lines 2466-2510 start the `dce_dc_dmu_ihc_dispdec` address block and define DC GPU timer fields for `V_UPDATE`, `VSTARTUP`, `READ`, and `READ_CNTL`. Timer start-position fields are packed per display pipe D1-D6 in 3-bit slots; `DC_GPU_TIMER_READ` exposes a full 32-bit read value; `DC_GPU_TIMER_READ_CNTL` includes a 7-bit read selector plus nominal vsync start-position fields.
- Lines 2511-3543 define the `DISP_INTERRUPT_STATUS` cascade through `DISP_INTERRUPT_STATUS_CONTINUE25`. These registers expose display interrupt pending/status bits for OPTC underflow, OTG IHC events, DIG/DP events, HPD/HPDRX, AUX, I2C, ABM, DMCU, WBSCL, DWB, HUBP, DCHUB, DPP, MPC, OPP, DCCG, DCPG domains, DSC, DMCUB mailbox/timer/fault events, MMHUBBUB, and continuation bits at bit 31. The continuation bits form a linked status chain: a high bit indicates that the next `DISP_INTERRUPT_STATUS_CONTINUE*` register has relevant status.
- Lines 3351-3410 add more DC GPU timer start-position fields for `VREADY`, `FLIP`, `V_UPDATE_NO_LOCK`, and `FLIP_AWAY`. `FLIP` and `FLIP_AWAY` cover D1-D8, while `VREADY` and `V_UPDATE_NO_LOCK` cover D1-D6.
- Lines 3544-4470 define many `*_INTERRUPT_DEST` registers. These route interrupt classes to destinations for DCCG, DMU, DCPG, MMHUBBUB, writeback, DCHUB, DPP perf counters, MPC, OPP, OPTC, OTG0-OTG5, DIG, I2C/DDC/HPD, DIO/DCIO, HPD, AZ audio, AUX, and DSC. Each field is generally a one-bit destination selector or route bit for a specific interrupt source.
- Lines 4471-4660 switch to the `dce_dc_dmu_dmcub_dispdec` address block and define DMCUB memory region windows. Region 0, 1, 2, 4, 5, 6, and 7 have low/high offset registers plus top-address and enable bits. Region 3 is subdivided into CW0-CW7 base/top/offset windows. Address masks use 29-bit top/base fields (`0x1FFFFFFF`), offset low masks usually start at bit 8 (`0xFFFFFF00`), and high offset fields expose 16 bits.
- Lines 4661-4721 define the start of DMCUB interrupt control: `DMCUB_INTERRUPT_ENABLE`, `DMCUB_INTERRUPT_ACK`, and the first two shifts of `DMCUB_INTERRUPT_STATUS`. Enable and ack fields cover timer0/1, inbox0/1 ready/done, outbox0/1 ready/done, GPINT0-2, and undefined-address fault.

## Control Flow

There is no executable control flow inside this chunk. The control-flow behavior is encoded indirectly by register naming and bit layout:

- Display interrupt status traversal depends on continuation fields such as `DISP_INTERRUPT_STATUS__DISP_INTERRUPT_STATUS_CONTINUE_MASK` and later `DISP_INTERRUPT_STATUS_CONTINUE*__DISP_INTERRUPT_STATUS_CONTINUE<N>_MASK` bits, usually at bit 31. Interrupt handling code can test these bits to decide whether to inspect the next status register in the chain.
- Interrupt enable, ack, status, and destination groups provide parallel register views. A driver can enable a source, route it to a destination, observe it in a status register, and clear or acknowledge it by writing the corresponding ack/clear bit.
- DMCUB region registers define address-window state; firmware setup code programs offset/base/top/enable fields before DMCUB uses the windows.

## State Model

The macros are stateless, but they describe mutable hardware state:

- Interrupt status registers represent pending hardware events.
- Interrupt clear/ack fields represent write-side state transitions that clear pending events.
- Interrupt enable and destination fields configure whether events are delivered and where they are routed.
- DC GPU timer registers expose latched timing positions and timer read selection.
- DMCUB region registers configure DMCUB-visible memory windows and code window subregions.

The register state is external to this header and lives in the GPU display/DMCUB hardware. The header only fixes field positions expected by the compiled driver.

## Dependencies

This chunk depends on the rest of `dcn_3_0_3_sh_mask.h` for surrounding field definitions and on `dcn_3_0_3_offset.h` for matching register offsets. Direct includes observed in this repository are:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn303.c`, which includes this header with `dcn_3_0_3_offset.h` and uses `FD_MASK`/`FD_SHIFT` style expansion for DMUB register tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn303/irq_service_dcn303.c`, which includes this header with DCN offsets and uses register/mask macros to build IRQ source metadata.

The macros also rely on common AMD display register-helper conventions: consumers concatenate register and field names to reach `<reg>__<field>_MASK` and `<reg>__<field>__SHIFT`.

## Risks And Maintenance Notes

- Generated-header fragility: hand edits can silently desynchronize field masks from silicon documentation or `dcn_3_0_3_offset.h`.
- Continuation chain correctness is critical. Missing or wrong bit-31 continuation masks could cause interrupt handlers to skip later status registers.
- Some names preserve hardware-spec spelling, including `OCCURED` and `REUEST`. Consumers must use the exact macro names; spelling cleanup would be an API break.
- Region address masks encode alignment and width assumptions. Incorrect shifts or masks could make DMCUB program invalid memory windows or overlap regions.
- The line range begins and ends inside logical register groups, so a merged report must avoid treating the edge groups as complete within this chunk alone.

## Unresolved Cross-Chunk References

- The `DMCU_INTERRUPT_TO_UC_XIRQ_IRQ_SEL_CONT2` register starts before this chunk at lines 2405-2408 with TXA-TXC shift definitions. This chunk only contains TXD-TXG shifts and TXA-TXG masks.
- `DMCUB_INTERRUPT_STATUS` starts at line 4719, but this chunk ends after the timer0/timer1 status shifts at lines 4720-4721. The remaining DMCUB status shifts and masks, including inbox/outbox, GPINT, fault, and any later DMCUB fields, are in the next chunk.
- Whole-file context is needed to map every `DISP_INTERRUPT_STATUS_CONTINUE*` status bit to matching enable/ack controls, because this chunk is only one slice of a much larger generated register map.
