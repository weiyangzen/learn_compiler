# Chunk Research: chunk_87d98eb51d28_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_sh_mask.h`  
Line range: 19746-22229

## Scope

This chunk is a generated AMD GC 11.5.0 register field mask header section. It contains preprocessor constants only: register field `__SHIFT` values and `_MASK` bitmasks, grouped by register comments and address-block comments. There are no functions, structs, executable statements, or runtime branches in this slice.

The chunk spans 2,484 lines with 2,161 `#define` entries: 1,082 shift definitions, 1,093 mask definitions, and register/address-block comments. It begins inside the `CB_COLOR7_INFO` field list and ends inside the `SPI_RESOURCE_RESERVE_CU_3` field list, so both ends depend on adjacent chunks for complete register-series context.

## Macro API

The public API is the generated macro naming contract consumed by AMDGPU register helpers:

- Field shifts use `REGISTER__FIELD__SHIFT`.
- Field masks use `REGISTER__FIELD_MASK`.
- Register names correspond to `regREGISTER` address macros in sibling offset headers, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`.
- C code can combine these constants with AMDGPU helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and `WREG32_FIELD15_PREREG`.

Visible register groups include:

- Color buffer target 7 and shared color-buffer series fields: tail of `CB_COLOR7_INFO`, `CB_COLOR7_ATTRIB`, `CB_COLOR7_FDCC_CONTROL`, `CB_COLOR7_DCC_BASE`, `CB_COLOR[0-7]_BASE_EXT`, `CB_COLOR[0-7]_DCC_BASE_EXT`, `CB_COLOR[0-7]_ATTRIB2`, and `CB_COLOR[0-7]_ATTRIB3`.
- PF/VF command processor and GRBM controls: `CONFIG_RESERVED_REG0/1`, `CP_MEC_CNTL`, `CP_ME_CNTL`, `GRBM_GFX_CNTL`, and `GRBM_NOWHERE`.
- PF/VF primitive assembly and scan converter controls: `PA_SC_VRS_SURFACE_CNTL`, `PA_SC_ENHANCE*`, binning controls/events/perf counters, FIFO sizing, trap-screen locks, `PA_PH_ENHANCE`, and light-shaft/binner timeout registers.
- PF/VF shader queue controls: `SQ_RUNTIME_CONFIG`, `SQ_DEBUG_STS_GLOBAL*`, `SH_MEM_BASES`, `SH_MEM_CONFIG`, `SQ_DEBUG`, and shader TBA/TMA address halves.
- PF-only control/debug blocks: `CP_FETCHER_SOURCE`, CP HPD ROQ/status fields, DIDT EDC controls/status/thresholds/stall patterns, SPI debug/arb/resource-limit fields, TCP invalidate/status/control fields, GDS controls, UTCL1 controls, and PMM/GCR controls.
- Power, current, and activity accounting registers under `gc_pfonly_gccacdec`: `GC_CAC_*`, `SE_CAC_*`, `GC_EDC_*`, throttle controls/status, stall-pattern controls, performance counters, indirect index/data registers, and many 16-bit CAC weight-pair registers.
- Start of `gc_pfonly2_spidec`: `SPI_RESOURCE_RESERVE_CU_0` through the shift definitions for `SPI_RESOURCE_RESERVE_CU_3`.

## Control Flow

This header has no local control flow. Runtime behavior is created only when driver code includes the header and uses the macros to compose or decode register values.

The practical flow in consumers is:

1. Select a `reg*` address from `gc_11_5_0_offset.h`.
2. Read or initialize a 32-bit register value.
3. Use this header's mask and shift macros, often through `REG_SET_FIELD` or `REG_GET_FIELD`, to isolate or set named hardware fields.
4. Write the result through SOC15 AMDGPU register accessors.

The chunk's address-block comments also encode access-domain expectations. Blocks labelled `gc_pfvf_*` are visible in PF/VF contexts, while `gc_pfonly_*` and `gc_pfonly2_*` indicate fields intended for physical-function-only programming paths.

## State

The file itself carries no mutable state, but the macros describe stateful hardware registers:

- Color-buffer state: render-target base/DCC base extensions, mip dimensions, depth/resource type, swizzle mode, FDCC/DCC compression controls, blend optimization flags, and per-target attributes.
- Command processor state: MEC/ME/PFP/CE pipe resets, halts, steps, pipe disables, and instruction-cache invalidation bits.
- Rasterization/binning state: VRS surface behavior, scan-converter enhancements, binning event enables, FIFO sizes, wave/table controls, trap-screen locks, and timeout/perf controls.
- Shader/debug state: SQ runtime/debug flags, shader trap memory address halves, SPI wave/debug/trap controls, shader resource limits, and compute wavefront context-save status.
- Cache/memory-system state: TCP invalidation and status/control bits, UTCL1 controls, GCR target disables, credit-safe bits, and GDS restore/enhancement fields.
- Power/throttle/accounting state: DIDT/EDC thresholds, hysteresis, throttle steps, stall patterns, PCC/PWRBRK counters, CAC aggregate windows, indirect CAC accessors, and many per-unit CAC weight fields.
- CU resource reservation state: `SPI_RESOURCE_RESERVE_CU_*` fields reserve VGPR, SGPR, LDS, waves, and barriers per compute-unit index.

Most values are 32-bit masks. Many CAC weight registers pack two 16-bit signal weights at shifts `0x0` and `0x10`; several aggregate, indirect-data, base-address, and counter registers expose full-width `0xFFFFFFFFL` masks.

## Dependencies

Primary dependencies visible from this chunk:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h` provides the matching `reg*` register addresses and `*_BASE_IDX` constants. Examples visible in the sibling file include `regCB_COLOR7_INFO`, `regCP_ME_CNTL`, `regGC_THROTTLE_CTRL`, and `regSPI_RESOURCE_RESERVE_CU_0`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v11_5_0.c` includes both `gc_11_5_0_offset.h` and this mask header, showing the normal pairing of address and field macros for GC 11.5.0 programming.
- AMDGPU SOC15 register helper macros, declared outside this chunk, define how `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` are combined.
- Hardware packet, firmware, and ASIC-family code for GC 11.5.0 depends on these generated definitions staying synchronized with the underlying register database. The file is not self-validating.

The chunk also depends structurally on neighboring parts of the same oversized header:

- The `CB_COLOR7_INFO` register starts before line 19746; this chunk only contains its `NUMBER_TYPE` and later field definitions plus masks.
- The `SPI_RESOURCE_RESERVE_CU_*` sequence continues after line 22229 with the remaining `SPI_RESOURCE_RESERVE_CU_3` masks and later CU indices.

## Risks And Edge Cases

- Manual edits are high risk because a one-bit shift or mask error silently redirects register programming to the wrong hardware field.
- The generated macro convention is part of the ABI between register headers and AMDGPU helper macros. Renaming a register or field macro can break compile-time consumers even if the numeric value is unchanged.
- The chunk mixes PF/VF and PF-only address blocks. Using PF-only fields in virtual-function paths can fail on SR-IOV systems or be intentionally delegated to the PF.
- Several controls affect reset, halt, step, cache invalidation, throttling, and debug/trap behavior. Incorrect writes can hang queues, lose context-save/debug state, misprogram cache invalidation, or disturb power throttling.
- Full-width masks such as `0xFFFFFFFFL` leave all validation to callers. There are no range checks in this header for base addresses, counters, indirect indices, or packed weight values.
- Repeated register families (`CB_COLOR[0-7]_*`, `PA_SC_BINNER_EVENT_CNTL_[0-3]`, CAC weight arrays, `SPI_RESOURCE_RESERVE_CU_*`) must remain numerically consistent across instances. Copy/paste or generator errors in one instance can be hard to detect by code review.
- The line range cuts through logical register groups. A merged report must avoid treating this chunk as the full `CB_COLOR7_INFO` or `SPI_RESOURCE_RESERVE_CU_*` definition set.

## Unresolved Cross-Chunk References

- The preceding chunk is needed for the beginning of `CB_COLOR7_INFO`, including `FORMAT` and `LINEAR_GENERAL` shift definitions and the surrounding `CB_COLOR7_BASE`/view context.
- Earlier chunks are needed for `CB_COLOR0` through `CB_COLOR6` base/view/info/FDCC patterns and for any address-block comments that precede the color-buffer section.
- The following chunk is needed to finish `SPI_RESOURCE_RESERVE_CU_3`, continue the remaining `SPI_RESOURCE_RESERVE_CU_*` indices, and identify later `gc_pfonly2_spidec` registers.
- The complete register address mapping is outside this file in `gc_11_5_0_offset.h`; this chunk only names fields, not MMIO addresses.
- The hardware semantics of enum-valued fields such as format, number type, swizzle mode, resource type, throttle levels, and CAC signal IDs are not defined in this mask header and must be resolved from AMD register documentation, enum headers, or driver call sites.
