# Chunk Research: chunk_f2ad036fa1d0_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`
Line range: 9827-12331

## Scope

This chunk covers a generated AMD DCN 2.0 register shift/mask header segment. It contains preprocessor constants only: `#define` macros for bit-field shifts and masks, grouped by hardware register comment headers and `addressBlock` comments. There are no functions, types, runtime statements, or executable control paths in this range.

The visible range starts in the tail of the `HUBPREQ0` register block with line-delivery, cursor-setting, reference-clock, DRQ-limit, and memory-power fields. It then defines full register-field maps for HUBPRET, cursor, performance-monitor, XFC, HUBP, and HUBPREQ instances for pipes 0, 1, and 2. The chunk ends mid-register at `DC_PERFMON9_PERFCOUNTER_STATE`, so the remaining fields for that register are in the next chunk.

The chunk contains 2,105 `#define` lines: 1,055 `__SHIFT` constants and 1,050 `_MASK` constants across 355 visible register names. The small mismatch is caused by the line-range boundary ending after several `DC_PERFMON9_PERFCOUNTER_STATE` shift macros but before the corresponding mask macros.

## APIs and Entry Points

This header segment exports macro constants consumed by AMDGPU DC register access code. The naming contract is:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted bit mask for the same field.

The visible exported macro families are:

- `HUBPREQ0_*` tail macros for line delivery timing, cursor request settings, reference-to-pixel clock conversion, DRQ delta limit, and HUBPREQ memory power control/status.
- `HUBPRET0_*`, `HUBPRET1_*`, and `HUBPRET2_*` macros for detiler/output control, memory power control/status, read-line windows, interrupt masks/status/clears, read-line value, and read-line status.
- `CURSOR0_0_*`, `CURSOR0_1_*`, and `CURSOR0_2_*` macros for cursor control, surface address, size, position, hot spot, stereo offsets, destination offset, cursor memory power, and DMDATA address/control/QoS/status/software data.
- `DC_PERFMON7_*`, `DC_PERFMON8_*`, and the beginning of `DC_PERFMON9_*` macros for display performance counter control, counter state, perfmon control, interrupt/misc compare values, and counter value registers.
- `HUBPXFC0_*` and `HUBPXFC1_*` macros for XFC control, xbuffer read base addresses and pitch, delay configuration, underflow status, slave VTG/scaler configuration, and MPC configuration.
- `HUBP1_*` and `HUBP2_*` macros for surface configuration, address/tiling config, primary/secondary viewport geometry, request-size config, HUBP control, clock control, VMPG config, debug DB, and measurement-window control.
- `HUBPREQ1_*` and `HUBPREQ2_*` macros for surface pitch/address/meta-address programming, flip/queue/frame-pacing controls, in-use and earliest-in-use addresses, TTU/QoS controls, VM aperture/page-table/protection-fault fields, blank/destination dimensions, prefetch/vblank/flip/nominal timing parameters, line-delivery settings, cursor request settings, and memory power control/status.

There are no C-callable APIs. The macro API is source-level and must remain synchronized with sibling offset/address headers and generated register lists.

## Register Block Inventory

Visible address blocks:

- Lines 9880-9988: `dce_dc_dcbubp0_dispdec_hubpret_dispdec`, exporting `HUBPRET0_*`.
- Lines 9989-10100: `dce_dc_dcbubp0_dispdec_cursor0_dispdec`, exporting `CURSOR0_0_*`.
- Lines 10101-10238: `dce_dc_dcbubp0_dispdec_hubp_dcperfmon_dc_perfmon_dispdec`, exporting `DC_PERFMON7_*`.
- Lines 10239-10326: `dce_dc_dcbubp0_dispdec_hubpxfc_dispdec`, exporting `HUBPXFC0_*`.
- Lines 10327-10516: `dce_dc_dcbubp1_dispdec_hubp_dispdec`, exporting `HUBP1_*`.
- Lines 10517-10974: `dce_dc_dcbubp1_dispdec_hubpreq_dispdec`, exporting `HUBPREQ1_*`.
- Lines 10975-11083: `dce_dc_dcbubp1_dispdec_hubpret_dispdec`, exporting `HUBPRET1_*`.
- Lines 11084-11195: `dce_dc_dcbubp1_dispdec_cursor0_dispdec`, exporting `CURSOR0_1_*`.
- Lines 11196-11333: `dce_dc_dcbubp1_dispdec_hubp_dcperfmon_dc_perfmon_dispdec`, exporting `DC_PERFMON8_*`.
- Lines 11334-11421: `dce_dc_dcbubp1_dispdec_hubpxfc_dispdec`, exporting `HUBPXFC1_*`.
- Lines 11422-11611: `dce_dc_dcbubp2_dispdec_hubp_dispdec`, exporting `HUBP2_*`.
- Lines 11612-12069: `dce_dc_dcbubp2_dispdec_hubpreq_dispdec`, exporting `HUBPREQ2_*`.
- Lines 12070-12178: `dce_dc_dcbubp2_dispdec_hubpret_dispdec`, exporting `HUBPRET2_*`.
- Lines 12179-12290: `dce_dc_dcbubp2_dispdec_cursor0_dispdec`, exporting `CURSOR0_2_*`.
- Lines 12291-12331: start of `dce_dc_dcbubp2_dispdec_hubp_dcperfmon_dc_perfmon_dispdec`, exporting the beginning of `DC_PERFMON9_*`.

The lines before 9880 are the continuation of the previous `HUBPREQ0` block, whose `addressBlock` comment is outside this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. Register comment headers identify one hardware register.
2. The shift macros for its fields appear first.
3. The mask macros for the same fields normally follow.
4. Related registers are grouped under `addressBlock` comments and repeated by pipe or hardware instance number.

Driver code elsewhere uses these constants with register read/modify/write helpers to compose or extract bit fields. The implied data flow is from generated hardware-register metadata to C preprocessor expansion, then into compiled register programming code.

## State and Data Model

The represented state is hardware state, not C in-memory state. Important state groups include:

- Surface scanout and memory layout state: `HUBP1_*`, `HUBP2_*`, `HUBPREQ1_*`, and `HUBPREQ2_*` surface config, pitch, address, meta-address, tiling, viewport, VM aperture, page table, and protection-fault fields.
- Flip and queue state: `DCSURF_FLIP_CONTROL`, `DCSURF_FLIP_CONTROL2`, `DCSURF_QUEUE_CONTROL`, frame-pacing counters, surface-flip interrupt fields, and in-use address fields.
- Timing and QoS state: TTU/QoS controls, prefetch/vblank/flip/nominal timing parameters, per-line delivery timing, blank offsets, destination dimensions, and reference-clock-to-pixel-clock conversion.
- Power-management state: HUBPREQ, HUBPRET, and cursor memory power force/disable/low-power-state fields and matching status fields.
- Cursor and metadata state: cursor enable/mode/address/size/position/hotspot/stereo/DMDATA fields for instances 0, 1, and 2.
- Interrupt/status state: HUBPRET read-line/vblank interrupt mask/type/clear/status fields, surface flip interrupt fields, XFC underflow status, cursor DMDATA status, and perfmon interrupt/status fields.
- Performance-monitor state: `DC_PERFMON7_*`, `DC_PERFMON8_*`, and partial `DC_PERFMON9_*` counter controls, counter states, compare-value interrupt configuration, and low/high counter values.
- XFC state: XFC enable/format/alpha/region/source-selection/delay/underflow/slave timing/scaler/MPC fields for instances 0 and 1.

The macros encode bit positions and masks as integer constants with an `L` suffix for masks. Consumers are responsible for shifting values into fields and preserving unrelated bits.

## Dependencies

Visible dependencies are structural and generated:

- The macros depend on the hardware register specification for DCN 2.0 and on the generator that emits AMD ASIC register headers.
- They depend on consistent naming with companion headers in the same generated register family, especially address/offset headers that define register addresses and any `*_SHIFT`/`*_MASK` consumers in the AMD display driver.
- Consumer code is expected to use Linux DRM/AMDGPU register helpers and DCN register tables that reference these names by exact token spelling.
- Repeated instance suffixes (`0`, `1`, `2`, and perfmon numbers `7`, `8`, `9`) depend on the surrounding file's larger pipe-instance layout; later chunks continue the same repetition for additional fields and blocks.

No external libraries, includes, functions, global variables, or conditional compilation directives are introduced in this range.

## Risks and Edge Cases

- The chunk begins mid-block. `HUBPREQ0_PER_LINE_DELIVERY_PRE` and later `HUBPREQ0_*` tail registers rely on `HUBPREQ0` context and earlier surface/VM/timing registers from the previous chunk.
- The chunk ends mid-register. `DC_PERFMON9_PERFCOUNTER_STATE` has only five shift macros visible through `PERFCOUNTER_CNT2_STATE__SHIFT`; remaining shifts and all visible masks for that register continue after line 12331.
- Macro correctness is all-or-nothing: a wrong shift or mask silently misprograms hardware fields. There is no type checking or range checking at the macro definition site.
- Naming drift is risky because consumers use exact preprocessor tokens. For example, `HUBPREQ1_*` and `HUBPREQ2_*` are nearly identical but instance-specific; accidental copy/paste or generation mismatch would compile while targeting the wrong hardware block.
- Several fields split addresses into low/high registers and sometimes add system/snoop/TMZ bits in high-address registers. Consumers must combine these consistently with address alignment expectations not visible in this chunk.
- Interrupt and status registers include mask, type, clear, raw status, and latched interrupt status fields in adjacent bits. Misusing a clear mask as a status mask would have side effects in hardware.
- Power-control fields mix multi-bit `*_FORCE` fields with single-bit disable fields and separate status fields. Values need semantic interpretation from hardware documentation outside this header.
- The repeated perfmon and XFC blocks are partial within the whole file; the exact mapping from `DC_PERFMON7/8/9` to display pipes and from `HUBPXFC0/1` to instances is inferred from `addressBlock` comments, not enforced by code here.

## Unresolved Cross-Chunk References

- Previous chunk lines 7158-9826 contain the beginning and most of `HUBPREQ0_*`, including the `addressBlock` comment and earlier surface, VM, prefetch, vblank, flip, and nominal timing fields that this chunk continues.
- Next chunk lines 12332-14832 continues `DC_PERFMON9_PERFCOUNTER_STATE` and likely completes the `DC_PERFMON9_*` block and following register-instance blocks.
- This chunk does not show the file header, include guard, generator provenance, or any comments defining register semantics beyond names.
- This chunk does not show companion address-offset macros or the AMD display driver call sites that combine these shifts and masks with register access helpers.
- Whole-file merge should reconcile repeated instance patterns across all 28 chunks of `dcn_2_0_0_sh_mask.h`; this chunk alone cannot prove that all pipe instances and perfmon numbers are complete or aligned.

## Summary

This chunk is a generated register-field map for a DCN 2.0 AMD display hardware header. It exports shift/mask macro constants for HUBPREQ/HUBPRET/HUBP/cursor/perfmon/XFC register fields across pipe instances 0, 1, and 2. Its main integration contract is exact macro naming and bit accuracy for low-level AMDGPU DC register programming. The highest risks are boundary incompleteness, silent hardware misconfiguration from incorrect masks or shifts, and copy-like instance repetition that can hide wrong-instance token references.
