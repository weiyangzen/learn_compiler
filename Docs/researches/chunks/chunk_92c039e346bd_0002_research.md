# Chunk Research: chunk_92c039e346bd_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`  
Line range: 2402-4864

## Scope

This chunk is a generated AMD DCN 3.1.5 register shift/mask header slice. It contains preprocessor constants only: each hardware register field is represented as paired `__SHIFT` and `MASK` macros. There are no C functions, data structures, inline helpers, or executable statements in this range.

The slice starts inside the `DC_PERFMON2` register group, covers the DMU interrupt handler/controller, DMU misc, display power-gating, DMCUB firmware interface, DWB top and color-processing blocks, and ends inside the `DC_PERFMON3_PERFMON_CNTL2` register group.

## APIs And Register Surface

- Public compile-time API is the macro naming convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Driver code includes this file and passes these constants into AMD display register helpers to build read-modify-write masks and field values.
- Lines 2402-2493 finish `DC_PERFMON2` fields: counter state selectors, monitor control, control2, counter-value interrupt/status/ack bits, low/high counter value fields, and read selectors.
- Lines 2498-3502 define `dce_dc_dmu_ihc_dispdec` fields: GPU timer start/read controls plus interrupt-destination routing registers for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DPP perf counters, MPC, OPP, OPTC/OTG0-5, DIG, I2C/DDC/HPD, DIO/DCIO, audio, AUX, DSC, and HPO.
- Lines 3504-3568 define `dce_dc_dmu_dmu_misc_dispdec` fields: pipe disable, DMU clock gating/status, DMU memory power control, DMCU/SMU interrupt message fields, Z-state/SOC access controls, deep-sleep force controls, and ZSC status bits.
- Lines 3569-3644 define `dce_dc_dmu_dc_pg_dispdec` fields: domain power-gating config/status for domains 0-3 and 16-18, plus `DC_IP_REQUEST_CNTL`.
- Lines 3645-4106 define `dce_dc_dmu_dmcub_dispdec` fields: DMCUB region offsets/top addresses, region3 CW0-CW7 base/top/offset registers, interrupt enable/ack/type, external interrupt context/ack, fault addresses, security controls, memory QoS, inbox/outbox base/size/read/write pointers, timers, scratch registers, main DMCUB control, GPINT data, light-sleep wake interrupt, memory power control, current timer, processor ID, and DMCUB soft reset in `DMCUB_CNTL2`.
- Lines 4107-4240 define `dce_dc_wb0_dispdec_dwb_top_dispdec` fields: DWB enable/clock gating, DWB memory power, frame-capture mode/flow/window/source sizing, update lock/pending, CRC controls/masks/values, output clamp/format, MMHUBBUB backpressure counters, host read rate, overflow status/counter, soft reset, and debug selection.
- Lines 4241-4780 define `dce_dc_wb0_dispdec_dwbcp_dispdec` fields: HDR multiplier, gamut remap mode/coefficient format, two 3x4 gamut remap matrices, output gamma controls, LUT index/data/control, RAM A and RAM B start/end/offset controls for B/G/R channels, and paired region descriptors for regions 0-33.
- Lines 4781-4864 begin `dce_dc_wb0_dispdec_wb_dcperfmon_dc_perfmon_dispdec` for `DC_PERFMON3`, covering counter control, control2, counter states, monitor control, and the first two fields of monitor control2 before the chunk ends.

## Control Flow

There is no runtime control flow in this chunk. The implied flow is a compile-time register-access flow:

1. A DCN 3.1.5 source file includes `dcn_3_1_5_sh_mask.h` together with matching register-address headers.
2. Local register tables or generated helper macros bind register names to these `SHIFT` and `MASK` constants.
3. Runtime code reads or writes memory-mapped registers, using the mask to isolate a field and the shift to encode or decode the field value.
4. Hardware then interprets the resulting register bits for interrupt routing, firmware mailbox state, power gating, DWB capture/color behavior, or performance monitoring.

This header does not sequence register writes itself; ordering constraints live in the AMD display driver code and in the hardware programming model outside this range.

## State And Invariants

- The state represented here is hardware register layout, not C-owned memory. Correctness depends on every macro matching the DCN 3.1.5 register specification exactly.
- Most fields are paired: every visible `__SHIFT` macro is expected to have a matching `_MASK` macro with the same register/field spelling. Driver helpers rely on that naming symmetry.
- Bit fields are packed into 32-bit register words. Masks use `L` suffix constants such as `0xFFFFFFFFL`, `0x80000000L`, and narrower packed masks.
- Many interrupt-destination registers encode one-bit route selectors per interrupt source. Examples include DMU mailbox/timer/GPINT/fault sources, DCHUB/DPP/MPC/OTG/DIG/HPD/AUX/DSC sources, and perf counter interrupts.
- Repeated domain/register families are intentionally patterned: `DOMAIN*_PG_CONFIG` and `DOMAIN*_PG_STATUS`; DMCUB region `0/1/2/4/5/6/7`; DMCUB region3 `CW0-CW7`; DWB OGAM RAM A/B regions `0_1` through `32_33`.
- The chunk begins and ends mid-family. `DC_PERFMON2_PERFCOUNTER_CNTL` and part of `DC_PERFMON2_PERFCOUNTER_STATE` are defined before line 2402; `DC_PERFMON3_PERFMON_CNTL2` continues after line 4864.

## Dependencies

- Direct consumers in this tree include DCN 3.1.5-specific AMD display code that includes this header, such as `dmub_dcn315.c`, `irq_service_dcn315.c`, GPIO factory/translation code, and `dcn315_resource.c`.
- The macros depend on matching DCN 3.1.5 register address definitions, normally provided by companion `dcn_3_1_5_*` headers. A mask without the matching address macro is not sufficient to access hardware.
- DMCUB fields depend on the display microcontroller firmware protocol: inbox/outbox pointers, GPINT data, scratch registers, fault registers, and security/reset controls must agree with firmware expectations.
- Interrupt-destination fields depend on IRQ service tables and interrupt source IDs elsewhere in the driver. These macros only define destination bits, not the mapping from kernel IRQ handlers to hardware events.
- DWB color/gamma fields depend on display writeback programming code and color-management data structures that compute matrices, LUT regions, offsets, slopes, and format/clamp values.
- Hardware power and clock fields depend on surrounding power-management code and sequencing. The header only exposes force, disable, state, and gate/status bit positions.

## Risks And Edge Cases

- Manual edits are high risk. A one-bit shift or mask error can route interrupts to the wrong destination, miss an ack/status bit, corrupt DMCUB mailbox pointers, or program writeback color/gamma incorrectly.
- The chunk contains many repeated macro families. Copy/paste errors are easy to miss because adjacent masks often differ only by nibble or register index.
- Some registers combine command, status, ack, and interrupt-type fields in one word, especially perfmon, DMCUB interrupt, and DWB overflow registers. Callers must avoid clearing sticky status or ack bits unintentionally during read-modify-write updates.
- Full-width masks such as `0xFFFFFFFFL` represent whole-register payload fields, while high-bit masks such as `0x80000000L` may be signed if handled carelessly outside unsigned register helper paths.
- DMCUB memory-region offset fields are split across low and high registers, with some low offsets shifted by `0x8`. Address programming must preserve alignment and high/low composition outside this header.
- DWB OGAM RAM A/B region tables use compact paired-region descriptors. Incorrect offsets or segment counts can distort the output gamma transfer function for writeback.
- The header is ASIC-specific. Reusing these masks for nearby DCN versions can be wrong even when register names match; nearby headers show similar but not always identical DMCUB control fields.

## Unresolved Cross-Chunk References

- The beginning of `DC_PERFMON2` is in the previous chunk, including earlier counter-control fields required to describe the full perfmon2 API.
- `DC_PERFMON3_PERFMON_CNTL2` is cut off at line 4864; later fields and masks for that register are in the next chunk.
- Register address macros, register-offset tables, and generated `*_MASK_SH_LIST` style aggregations are outside this chunk, so this report cannot verify every consumer binding.
- Runtime programming order for interrupt routing, power-gating, DMCUB boot/mailbox setup, and DWB color programming is implemented in C source outside this generated header.
- The source generator or hardware register database that produced this header is not visible in this slice; provenance and regeneration rules require cross-file or external build-system context.
