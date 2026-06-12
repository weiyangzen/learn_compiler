# Chunk Research: chunk_75905c9f07df_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 9708-12040

## Scope

This chunk is a middle slice of the generated DCN 3.1.4 ASIC register shift/mask header. It contains 2,333 source lines and 2,186 `#define` constants. The chunk starts inside the `DC_PERFMON0_PERFCOUNTER_CNTL` register field list and ends inside the `DISP_INTERRUPT_STATUS` register field list, so it is not a syntactically or semantically complete register-block slice by itself.

The visible content defines preprocessor constants only. There are no C functions, structs, enums, inline helpers, includes, or conditional directives in this range.

## APIs And Constants Defined

The exported surface is a large set of register-field macro names with the pattern:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros are consumed as compile-time constants by AMD display register access code and register-list macros elsewhere in the driver. The visible groups cover these address blocks:

- `dce_dc_dccg_dccg_dcperfmon0_dc_perfmon_dispdec`: tail of `DC_PERFMON0_PERFCOUNTER_CNTL`, then `DC_PERFMON0_PERFCOUNTER_CNTL2`, `DC_PERFMON0_PERFCOUNTER_STATE`, `DC_PERFMON0_PERFMON_CNTL`, `DC_PERFMON0_PERFMON_CNTL2`, counter-value interrupt/status, and high/low read registers.
- `dce_dc_dccg_dccg_dcperfmon1_dc_perfmon_dispdec`: complete visible `DC_PERFMON1` performance-counter/perfmon field set.
- `dce_dc_dmu_dc_pg_dispdec`: display power-gating domain config/status registers for domains 0-3 and 16-19, plus DCPG interrupt status/control and `DC_IP_REQUEST_CNTL`.
- `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec`: complete visible `DC_PERFMON2` performance-counter/perfmon field set.
- `dce_dc_dmu_dmu_misc_dispdec`: DMU pipe disable, clock control, memory power control, SMU interrupt, zero-skipping control/status, and deep-sleep force allowance fields.
- `dce_dc_dmu_dmcu_dispdec`: DMCU control/status, firmware address/checksum, RAM access, event trigger, interrupt routing/status, communication mailbox, perfmon interrupt routing/status, DPRX interrupt routing/status, continuation interrupt registers, and interrupt counters.
- `dce_dc_dmu_ihc_dispdec`: GPU timer start/read controls and the beginning of display interrupt status for pipe/link 1.

Representative register families include `DC_PERFMON0/1/2_*`, `DOMAIN*_PG_*`, `DCPG_INTERRUPT_*`, `DMU_*`, `DMCU_*`, `MASTER_COMM_*`, `SLAVE_COMM_*`, `DMCU_PERFMON_INTERRUPT_*`, `DMCU_DPRX_INTERRUPT_*`, `DC_GPU_TIMER_*`, and the first part of `DISP_INTERRUPT_STATUS`.

## Control Flow

There is no executable control flow in this chunk. The practical flow is compile-time substitution:

1. Driver code includes this generated header, usually through AMD DC register headers.
2. Register-access helpers combine a field value with the `__SHIFT` and `_MASK` macros to encode or decode a 32-bit MMIO register value.
3. Callers write fields such as interrupt enables, clear bits, memory power force bits, mailbox commands, or perfmon configuration fields to hardware registers.
4. Callers read status fields such as DMCU interrupt occurrences, power-gating states, perfmon counter state, GPU timer reads, or display interrupt bits and decode them with the same constants.

Because the file only provides numeric constants, ordering in this chunk does not create runtime sequencing. Hardware behavior is driven by the register accesses in other source files.

## State And Hardware Effects

The macros do not allocate or mutate C state. They describe bit positions and masks for external display hardware state:

- Perfmon state: `DC_PERFMON0/1/2` fields configure event selection, counter value source, increment mode, run-enable mode, hardware stop controls, counter state, interrupt status/ack bits, and readback selection.
- Power-gating state: `DOMAIN*_PG_CONFIG` and `DOMAIN*_PG_STATUS` expose domain power force and status fields; DCPG interrupt registers expose power-up/down occurrence, clear, mask, type, and select fields for domains 0-3 and 16-19.
- DMU and DMCU control state: fields cover DMCU enable/reset/status, firmware program-counter/start/end/ISR addresses, IRAM/ERAM access, events, scratch, clock gating, and memory power controls.
- Interrupt routing state: DMCU interrupt status/enable/XIRQ selection macros map many display, AUX, HPD, ABM, perfmon, DPRX, and DCPG events either to the host or to the microcontroller.
- Mailbox state: `MASTER_COMM_*` and `SLAVE_COMM_*` data/command/control fields define the host-to-DMCU and DMCU-to-host communication registers.
- Timer and IHC state: `DC_GPU_TIMER_*` and `DISP_INTERRUPT_STATUS` fields describe GPU timer read/start-position controls and top-level display interrupt status bits.

Incorrect constants in this chunk would not fail locally, but would silently encode or decode the wrong hardware bit.

## Dependencies

This chunk depends on the surrounding generated register-header contract:

- Register address definitions are not present here; they are expected in sibling generated headers such as DCN 3.1.4 offset/address headers.
- Field accessor macros in AMDGPU DC code typically require both a register address macro and the matching `__SHIFT`/`_MASK` macros from this file.
- The constants assume 32-bit register fields; masks are written as hexadecimal literals with an `L` suffix.
- Register names and field names must match the naming expected by DC hardware abstraction macros and by higher-level display code that references DMCU, DMU, DCPG, IHC, and perfmon registers.

No local type definitions or functions are required in this chunk because the C preprocessor consumes these definitions directly.

## Risks And Invariants

- Boundary risk: line 9708 starts after earlier `DC_PERFMON0_PERFCOUNTER_CNTL` fields such as event selection and run-enable fields; any merge must include the previous chunk for the complete register definition.
- Boundary risk: line 12040 ends before the remaining `DISP_INTERRUPT_STATUS` masks for ABM and continuation bits; the next chunk is needed to complete that register and the following continuation status registers.
- Generated-file risk: manual edits can desynchronize this mask header from the corresponding offset header or from AMD hardware register specifications.
- Bitfield integrity risk: every `__SHIFT` must match its `_MASK`. Several registers reuse dense interrupt layouts where status, clear, enable, and XIRQ select fields share related bit positions; a one-bit error can route or clear the wrong interrupt.
- Naming risk: fields such as `*_INT_MASK_MASK` encode a hardware field named `*_INT_MASK`; the doubled `MASK_MASK` suffix is intentional in this generated naming scheme and should not be normalized away.
- Register-family repetition risk: `DC_PERFMON0`, `DC_PERFMON1`, and `DC_PERFMON2` are nearly identical. Bulk replacement or deduplication must preserve instance numbers and address-block association.
- Status/clear aliasing risk: many interrupt status and clear fields intentionally use the same mask value. Consumers need to know whether a register access is read-status or write-clear from the register semantics, not from the mask name alone.

## Unresolved Cross-Chunk References

- The start of `DC_PERFMON0_PERFCOUNTER_CNTL` is before line 9708 and is required to describe all fields in that register.
- The rest of `DISP_INTERRUPT_STATUS` and the `DISP_INTERRUPT_STATUS_CONTINUE*` chain begin after line 12040.
- The header guard, include context, and any generated-file metadata are outside this chunk.
- The address/offset macros that pair with these shift/mask constants are outside this file range.
- Runtime users that program DMCU firmware loading, perfmon counters, DCPG power domains, IHC timers, mailbox commands, and interrupt routing are outside this chunk and must be researched separately to confirm which fields are active on DCN 3.1.4.
