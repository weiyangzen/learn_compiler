# Chunk Research: chunk_975973d785cd_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 27467-30105

## Scope

This chunk is a middle slice of the generated GFX10.3.0 graphics-core register shift/mask header. It contains C preprocessor constants for hardware register bitfields only: every substantive definition is a `#define` ending in `__SHIFT` or `_MASK`.

The range starts at the final mask line for `GUS_SDP_VCC_RESERVE0`, then covers complete field definitions for GUS, GL1, CH/CHA/CHC/CHCG, GL2/GL2A, several performance-counter data address blocks, VM L2 and SDMA performance-counter data blocks, and much of the `gc_perfsdec` performance-counter select block. It ends partway through `SQ_PERFCOUNTER_CTRL`, after the first five enable-field shift macros and before the remaining shifts and all masks for that register.

No functions, structs, enums, typedefs, inline helpers, or executable statements are present. The visible range has 2,639 lines, 497 register/comment markers, 1,062 visible `__SHIFT` defines, and 1,058 visible `_MASK` defines. The shift/mask count mismatch is caused by chunk boundaries that split complete register definitions.

## APIs And Data Defined

- The public surface is macro constants named `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `__SHIFT` constants give the bit position of a field within a 32-bit MMIO register.
- `_MASK` constants give the already-shifted bitmask for the same field.
- Most macros use `L`-suffixed hexadecimal masks, including full-width fields such as `0xFFFFFFFFL` and high-bit fields such as `0x80000000L`.
- Register comment lines group the generated defines by register and by address block. Visible address blocks are `gc_gl1dec`, `gc_chdec`, `gc_gl2dec`, `gc_perfddec`, `gc_gcvml2prdec`, `gc_gcvml2perfddec`, `gc_sdma0_sdma0perfddec`, `gc_sdma1_sdma1perfddec`, `gc_sdma2_sdma2perfddec`, `gc_sdma3_sdma3perfddec`, and `gc_perfsdec`.

Major visible register families include:

- GUS SDP reservation and request control fields: VC credit reservation for `GUS_SDP_VCC_RESERVE1` and `GUS_SDP_VCD_RESERVE0/1`, request pass/power override controls, inner-domain mode, latency-sampling filters, error status/clear bits, SDP enable, and write-response FIFO threshold.
- GUS L1 counter fields: repeated `COUNT` full-width fields for channel 0/1 and SA0-SA3 command/data/data_u in/out counters.
- GL1/GL1C fields: DRAM burst mask, arbiter busy status, pipe steering, GL1C input/output FIFO status, GL2 stall status, tag/status bits, UTCL0 control/status/retry fields, GPUVM invalidation mode, snoop control, page-size behavior, and clock-gating disable bits.
- CH/CHA/CHC/CHCG fields: channel arbitration control, burst control, request/data credit programming, client free-delay nibbles, pipe steering, VC5 enable, CHC and CHCG buffer/credit controls, status/busy/stall fields, inflight request counters, and latency FIFO state.
- GL2/GL2A fields: L2 cache control, metadata and writeback behavior, address-match masks/sizes, writeback/invalidate done bit, soft reset halt bit, CM control/stall fields, MDC prefetch controls, load-balance counter controls/data/selectors, GL2A address/priority disables, and GL2 pipe-to-channel steering.
- Performance-counter data registers: many `*_PERFCOUNTER*_LO` and `*_HI` registers expose full-width `PERFCOUNTER` or `PERFCOUNTER_HI` fields for CP, GRBM, GE, PA, SPI, SQ, SX, GDS, TA, TD, TCP, GL2, GL1, CH, CB, DB, RLC, RMI, UTCL1, GCR, PA_PH, CHA, GUS, VM L2, SDMA0-SDMA3, and related blocks.
- Performance-counter select/control registers: CPG/CPC/CPF selectors, CP perfmon control, TC perf window selects, latency stats selects, draw-object/window controls, GRBM global and per-SE user-defined busy masks, GE1/GE2/PA/SPI/SQ counter selectors, SPI bins, and the beginning of SQ perfcounter control.

## Control Flow

There is no runtime control flow in the chunk. These macros influence runtime behavior only when included by AMDGPU, KFD, SDMA, power-management, or profiling code that reads or writes GFX10.3.0 MMIO registers.

The consuming pattern is normally:

1. Include `gc_10_3_0_offset.h` for register addresses and `gc_10_3_0_sh_mask.h` for bitfields.
2. Read or compose a 32-bit register value through helpers such as `RREG32`, `WREG32`, `WREG32_P`, `REG_SET_FIELD`, `REG_GET_FIELD`, or token-pasting field helpers.
3. Clear the relevant `_MASK`, insert a value shifted by `__SHIFT`, or extract a field by masking and shifting down.
4. Write the updated value back to the hardware register or use extracted status/counter values in driver decisions.

The chunk also supports indirect control in performance tooling: select registers determine which hardware events are counted, counter data registers expose sampled counts, and status fields can drive wait/poll/error paths in consumers outside this header.

## State And Data Effects

- The chunk itself is immutable compile-time data and performs no reads, writes, allocation, locking, or error handling.
- Consumer writes using these masks can change graphics memory-system behavior, cache policies, VM invalidation behavior, arbitration, pipe/channel steering, clock-gating behavior, SDP request handling, and performance-counter selection.
- Consumer reads using these masks can observe FIFO pressure, arbiter busy state, tag stalls, GPUVM fault/retry/PRT status, cache-controller state, inflight request counts, draw-window counters, latency statistics, and performance-counter values.
- Counter register pairs with `LO`/`HI` fields form 64-bit logical counter values in consumer code even though each macro describes a 32-bit register field.
- Repeated selector forms encode multiple event selectors in one register, such as `PERF_SEL`, `PERF_SEL1`, `PERF_SEL2`, `PERF_SEL3`, plus mode fields. Positional field integrity is therefore part of the state contract.

## Dependencies

- This header depends on its generated register-offset companion, typically `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`, to identify the MMIO addresses whose fields are described here.
- Known include consumers in this tree include `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_sdma.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c`.
- Consumers depend on AMD register helper macros and MMIO functions that use `__SHIFT` and `_MASK` constants by token pasting or direct reference.
- The meaning of event selector values is not defined in this chunk; performance-monitor users need the matching hardware documentation or generated event lists to map numeric selector values to events.
- The surrounding generated header supplies definitions before and after this range, including partial register definitions split by the requested boundaries.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single wrong shift or mask can silently program the wrong hardware bitfield.
- Shift and mask pairs must stay aligned: `mask >> shift` should represent the intended field width. The chunk boundaries prevent this check for the first visible `GUS_SDP_VCC_RESERVE0` line and for the trailing partial `SQ_PERFCOUNTER_CTRL`.
- Exact macro names are API surface. Token-pasting helpers rely on spelling, suffix order, and register/field names such as `REG__FIELD__SHIFT` and `REG__FIELD_MASK`.
- Some names intentionally contain repeated `MASK`, for example user-defined busy-mask fields ending in `_MASK_MASK`; this is generated naming, not a typo.
- Many blocks are regular but not identical. `GRBM_PERFCOUNTER*_SELECT`, `GRBM_SE*_PERFCOUNTER_SELECT`, `SPI_PERFCOUNTER*_SELECT`, and `SQ_PERFCOUNTER*_SELECT` have similar layouts with different field widths and busy-mask sets; mechanical copy edits can compile while changing profiling behavior.
- Full-width masks such as `0xFFFFFFFFL` describe whole-register data fields. Treating them as signed values or narrowing them in downstream tooling can corrupt extraction or formatting.
- High-bit masks such as `0x80000000L` rely on unsigned-style bit operations in consumers. Static analysis or ports should avoid signed-overflow assumptions.
- Status and clear fields share registers in several places, such as `GUS_ERR_STATUS__CLEAR_ERROR_STATUS_MASK`; writes must preserve unrelated status bits according to the hardware write semantics, which are not documented in this header.
- Generated register order is not runtime control flow, but it is useful for correlating with offset headers and hardware docs. Reordering may harm generated-diff review and external tooling even if C compilation still succeeds.

## Unresolved Cross-Chunk References

- Line 27467 is only `GUS_SDP_VCC_RESERVE0__VC4_CREDITS_MASK`; the corresponding register comment and all shifts plus earlier masks are before this chunk.
- `SQ_PERFCOUNTER_CTRL` starts at line 30100 but continues after line 30105 with additional shift macros and all mask macros.
- The include guard, file license, and earlier GC register field blocks are outside this range.
- The rest of `gc_10_3_0_sh_mask.h` after this chunk contains more SQ perfcounter control fields and later register bit definitions needed for a complete per-file view.
- The matching offset addresses, base indexes, and register access call sites are outside this chunk, so this report cannot validate absolute addresses or all runtime paths using these fields.
- Hardware event encodings for `PERF_SEL*`, counter modes, SPM modes, and perf modes are not visible here.
