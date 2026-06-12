# Chunk Research: chunk_3e9ebe4c51bb_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`
Line range: 12782-15099

## Scope and Role

This chunk is a middle slice of the generated AMD DCN 4.2.0 shift/mask register-field header. It contains no C functions, structs, enums, or runtime branches. Its exported API is a set of preprocessor constants used by AMD display driver code to encode and decode MMIO register fields for DCN 4.2.0 display, DMU, power-gating, performance-counter, timer, and interrupt blocks.

Within the requested range there are 2,191 visible `#define` entries: 1,102 `__SHIFT` constants and 1,089 `_MASK` constants. The imbalance is expected for this chunk boundary: the range starts with two trailing masks from `DC_PERFMON1_PERFCOUNTER_STATE` and ends after shift definitions for the start of `DIG_INTERRUPT_DEST`, before that register's masks appear in the next chunk.

## APIs and Macro Families

The visible API convention is:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset of a field within a hardware register.
- `<REGISTER>__<FIELD>_MASK`: already-positioned bit mask for the same field.

Major macro groups visible in this chunk:

- Lines 12782-12852: tail of `DC_PERFMON1_PERFCOUNTER_STATE`, plus `DC_PERFMON1_PERFMON_CNTL`, `DC_PERFMON1_PERFMON_CNTL2`, `DC_PERFMON1_PERFMON_CVALUE_INT_MISC`, `DC_PERFMON1_PERFMON_CVALUE_LOW`, `DC_PERFMON1_PERFMON_HI`, and `DC_PERFMON1_PERFMON_LOW`.
- Lines 12854-13153, address block `dce_dc_dmu_dc_pg_dispdec`: display power-gating domain fields for domains 0-3, 16-19, and 22-26; `DCPG_INTERRUPT_STATUS*`; `DCPG_INTERRUPT_CONTROL_*`; `DC_IP_REQUEST_CNTL`; and `LONO_MEM_PWR_REQ_CNTL`.
- Lines 13155-13291, address block `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec`: complete `DC_PERFMON2_*` performance-counter control, state, interrupt, counter-value, high, and low field definitions.
- Lines 13293-13389, address block `dce_dc_dmu_dmu_misc_dispdec`: DMU miscellaneous fields including pipe disable, DMU clock control, DMCUB/SMU interrupt control, zero-skip control/status, deep-sleep force allowance, display/SOC clock CGTT block controls, and ZPR clock ungate delay.
- Lines 13391-15099, address block `dce_dc_dmu_ihc_dispdec`: GPU timer start-position/read selectors, a long `DISP_INTERRUPT_STATUS` continuation chain through `DISP_INTERRUPT_STATUS_CONTINUE25`, and interrupt destination registers for DCCG, DMU, DCPG, MMHUBBUB, WB, DCHUB, DCHUB perf counters, DPP perf counters, MPC, OPP, OPTC, OTG0-OTG5, and the beginning of DIG.

The `DISP_INTERRUPT_STATUS*` family is the largest group. It maps display interrupt summary bits across many continuation registers: OTG/OPTC underflow and timing events, DIG/AUX/HPD events, writeback and DCHUB events, DPP and MPC perf-counter events, DCPG power events, DSC perf/core-error events, DMCUB mailbox/timer/fault events, DPIA, HPO perfmon, and MMHUBBUB warmup.

The interrupt destination families mirror many of those status sources and define where the interrupt handler controller routes events. Examples include `DMU_INTERRUPT_DEST*` for DMCUB timer/mailbox/fault events, `DCPG_INTERRUPT_DEST*` for power-domain up/down events, and `OTG0_INTERRUPT_DEST` through `OTG5_INTERRUPT_DEST` for per-timing-generator events such as DRR timing, vupdate, snapshot, force-count, trigger, vertical, vstartup, vready, vsync nominal, and vupdate-no-lock.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is created by consumers that combine these macros with matching register offsets and hardware access helpers.

The visible field layout does imply hardware traversal patterns:

- `DISP_INTERRUPT_STATUS` and many `DISP_INTERRUPT_STATUS_CONTINUE*` registers contain a high-bit continuation field, so interrupt-summary readers must follow the continuation chain when the corresponding bit is set.
- `DCPG_INTERRUPT_CONTROL_*` fields pair interrupt mask bits with clear bits for each represented power domain, so control-flow in driver interrupt handlers likely masks, observes, and clears domain up/down events using these constants.
- `PERFMON*_CNTL`, `PERFCOUNTER_STATE`, and counter-value fields describe a configure, enable, sample, and interrupt-ack pattern for hardware performance counters.
- `*_INTERRUPT_DEST` fields are routing configuration data, not status. Driver code must program them consistently with the status registers and interrupt service tables.

## State and Data Semantics

This header has no mutable software state. It models hardware state by assigning stable bit positions and masks to fields in DCN 4.2.0 registers.

Important represented hardware state includes:

- Performance-monitor state: selected event, value source, increment mode, hardware control selectors, counter state selectors, counter-off interrupt enable/status/ack, high/low counter values, and read-select fields for `DC_PERFMON1` tail definitions and full `DC_PERFMON2` definitions.
- Display power-gating state: per-domain force-on and gate request bits, desired power state, PGFSM status, power-up/down interrupt occurrence, masks, and clear bits for domains 0-3, 16-19, and 22-26.
- DMU miscellaneous state: disabled DC pipe mask, DMU clock and reference clock controls, DMCUB-to-SMU and SMU interrupt controls, zero-skip controls/status, memory power request disable, CGTT block controls, and clock ungate delay.
- IHC/display interrupt state: status bits spanning display pipelines, OTGs, DIG links, AUX/HPD, writeback, DCHUB, DPP, MPC, DCPG, DSC, DMCUB, DPIA, HPO, and MMHUBBUB.
- Interrupt routing state: destination selectors for DCCG, DMU, DCPG, hub, writeback, DPP/MPC/perf counters, OPTC/OTG, and the start of DIG routing.
- GPU timer state: per-display start-position fields for vupdate, vstartup, vready, flip, vupdate-no-lock, and flip-away, plus timer read selection/readback.

Masks are already shifted constants with an `L` suffix. Callers should use them with the AMD display register helper convention rather than treating them as unshifted field widths.

## Dependencies and Integration Points

This chunk depends only on the C preprocessor, but it is not useful alone. It must be paired with the matching offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_offset.h` and the AMD display register helper macros that expect the `REG__FIELD__SHIFT` and `REG__FIELD_MASK` naming scheme.

Repository consumers that include this exact mask header include:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn42/irq_service_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_factory_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/gpio/dcn42/hw_translate_dcn42.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn42/dcn42_resource.c`

Those consumers supply the actual register access flow, IRQ tables, GPIO mappings, clock-manager programming, resource initialization, and DMUB register table construction. This chunk only supplies field metadata.

## Risks

- The file is generated-style hardware metadata. Manual edits can introduce silent MMIO corruption if a shift or mask is off by one bit.
- The `DISP_INTERRUPT_STATUS_CONTINUE*` sequence is broad and sparse. Missing or mismatched continuation bits can make interrupt handlers miss downstream status registers.
- Interrupt status and interrupt destination registers have similar event names but different semantics. Using a destination mask as a status mask, or vice versa, would configure routing instead of acknowledging or testing an interrupt.
- Some field names preserve hardware naming quirks such as `OCCURED`. Search tools and generated tables must match the exact spelling.
- This chunk crosses address blocks and functional areas, so a partial merge or per-block regeneration could accidentally mix incompatible offset and mask versions.
- The header encodes bit layout only. It does not express access type, reset value, write-one-to-clear behavior, sticky status behavior, or sequencing constraints; those must come from hardware specs or higher-level driver code.

## Unresolved Cross-Chunk References

- The chunk starts after the `DC_PERFMON1_PERFCOUNTER_STATE` shift definitions. Lines before 12782 are needed to see the complete register family and verify all counter-state fields have matching shift/mask pairs.
- The chunk ends inside `DIG_INTERRUPT_DEST`. Lines after 15099 are needed for `DIGH_FAST_TRAINING_COMPLETE_INTERRUPT_DEST__SHIFT` and the corresponding masks for all DIG video-stream-disable and fast-training-complete destination fields.
- The full `DISP_INTERRUPT_STATUS` chain starts in this chunk but may be interpreted by IRQ code and field-list macros outside this slice; whole-file research should reconcile these fields with `irq_service_dcn42.c`.
- Field completeness should be checked against `dcn_4_2_0_offset.h` and the adjacent chunks because this chunk contains only masks/shifts, not register addresses or register-list membership.
