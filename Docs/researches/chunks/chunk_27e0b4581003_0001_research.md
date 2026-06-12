# Chunk Research: chunk_27e0b4581003_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_offset.h`
Line range: 1-2466

## Scope

This chunk is the opening slice of the generated MMHUB 1.8.0 register-offset header. It contains the AMD MIT-style license, opens the `_mmhub_1_8_0_OFFSET_HEADER` include guard, and defines MMHUB register offset macros plus their `*_BASE_IDX` segment selectors.

The range is data-only preprocessor content. It has no C functions, structs, enums, inline helpers, or executable statements. Visible address blocks cover the five DAGB decoders, the five MMEA decoders, and the beginning of the PCTL decoder:

- `aid_mmhub_dagb_dagbdec0` at base address `0x60000`, lines 28-287, `regDAGB0_*`.
- `aid_mmhub_dagb_dagbdec1` at base address `0x60200`, lines 288-543, `regDAGB1_*`.
- `aid_mmhub_dagb_dagbdec2` at base address `0x60400`, lines 544-795, `regDAGB2_*`.
- `aid_mmhub_dagb_dagbdec3` at base address `0x60600`, lines 796-1047, `regDAGB3_*`.
- `aid_mmhub_dagb_dagbdec4` at base address `0x60800`, lines 1048-1299, `regDAGB4_*`.
- `aid_mmhub_ea_mmeadec0` at base address `0x60c00`, lines 1300-1525, `regMMEA0_*`.
- `aid_mmhub_ea_mmeadec1` at base address `0x61100`, lines 1526-1751, `regMMEA1_*`.
- `aid_mmhub_ea_mmeadec2` at base address `0x61600`, lines 1752-1977, `regMMEA2_*`.
- `aid_mmhub_ea_mmeadec3` at base address `0x61b00`, lines 1978-2202, `regMMEA3_*`.
- `aid_mmhub_ea_mmeadec4` at base address `0x62000`, lines 2203-2427, `regMMEA4_*`.
- `aid_mmhub_pctldec0` at base address `0x62a00`, lines 2428-2466, partial `regPCTL0_*`.

## APIs And Data Defined

The public API surface is a set of C preprocessor macros named `reg<REGISTER>` and `reg<REGISTER>_BASE_IDX`. The `reg<REGISTER>` macro provides a register offset, while the paired `*_BASE_IDX` macro selects the MMHUB segment index used by SOC15 register-address helpers. All visible `*_BASE_IDX` values in this chunk are `0`.

The chunk contains 2,400 visible `#define` lines: 1,201 offset-like macros and 1,199 `*_BASE_IDX` macros. The mismatch is expected for this slice because the include guard macro is counted as an offset-like define and the range ends immediately after `regPCTL0_SLICE4_CFG_DAGB_BUSY`, before its paired `regPCTL0_SLICE4_CFG_DAGB_BUSY_BASE_IDX` on line 2467.

Major visible register families include:

- DAGB read-client and write-client configuration: `RDCLI0` through `RDCLI15`, `WRCLI0` through `WRCLI15`, read/write control, GMI control, address/data DAGB routing, max-burst and lazy-timer controls, virtual-channel controls, credit controls, and pending-status registers.
- DAGB cache, snoop, and allocation controls: `RDCLI_GPU_SNOOP_OVERRIDE`, `WRCLI_GPU_SNOOP_OVERRIDE`, override-value registers, no-allocate override registers, SDP priority and reserve registers, fatal-error controls/status, FIFO/credit status, perf counters, and `L1TLB_REG_RW`.
- Repeated DAGB instances 0-4. `DAGB0` has 256 visible defines, `DAGB1` has 252, and `DAGB2` through `DAGB4` each have 248 in this slice. The numeric offsets are instance-strided from `0x0000` through `0x090f` region coverage.
- MMEA arbitration and client grouping: DRAM/GMI/IO read and write client-to-group maps, combine flush controls, group burst controls, priority aging, queuing, fixed priority, urgency, urgency masking, and quantized priority controls.
- MMEA SDP and reliability controls: SDP arbitration and priority registers, credits, tag/VCC/VCD reserves, request control, misc registers, latency sampling, perf counter result/config registers, correctable and uncorrectable error status registers, DSM controls, clock control, EDC mode, and always-on misc state.
- Partial PCTL deep-sleep and slice state: `regPCTL0_CTRL`, MMHUB deep-sleep inband/override registers, power-gating deep-sleep ignore registers, and per-slice DAGB busy/deep-sleep allow controls for slices 0-4 up to `regPCTL0_SLICE4_CFG_DAGB_BUSY`.

## Control Flow

There is no runtime control flow inside this chunk. Its effect is through compile-time symbol substitution in MMIO access macros and RAS register tables.

Typical consuming flow:

1. `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c` includes this header with `mmhub_1_8_0_sh_mask.h`.
2. Register access macros such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32_SOC15_OFFSET`, and `WREG32_SOC15_OFFSET` paste or reference `reg##_BASE_IDX` and `reg` together.
3. `SOC15_REG_OFFSET(ip, inst, reg)` expands through `adev->reg_offset[ip##_HWIP][inst][reg##_BASE_IDX] + reg`, so the offset and base-index macros in this header jointly select an absolute MMIO address.
4. Runtime MMHUB initialization, GART setup, TLB/cache programming, snoop override programming, fault handling, RAS query/reset, and clock-gating hooks then read or write those computed addresses.

Visible examples from the consumer include `mmhub_v1_8_init_snoop_override_regs()`, which computes a DAGB instance stride as `regDAGB1_WRCLI_GPU_SNOOP_OVERRIDE - regDAGB0_WRCLI_GPU_SNOOP_OVERRIDE` and loops over five DAGB instances with `RREG32_SOC15_OFFSET`/`WREG32_SOC15_OFFSET`. RAS tables use `AMDGPU_RAS_REG_ENTRY(MMHUB, 0, regMMEA*_CE_ERR_STATUS_LO, regMMEA*_CE_ERR_STATUS_HI)` and corresponding UE status registers; that macro captures both offset and `*_BASE_IDX` values for later address construction.

## State And Data Effects

This header has no mutable state and performs no reads or writes directly. Its constants define compile-time address data for hardware state that is mutated elsewhere.

Consumer-visible state affected by these constants includes DAGB read/write client routing, virtual-channel and credit policy, GPU snoop override bits, SDP arbitration and reserve policy, fatal-error status/control, performance counters, MMEA DRAM/GMI/IO priority and grouping policy, MMEA RAS status, DSM/EDC control, and PCTL deep-sleep gating inputs.

The offset/base-index pair is the key data invariant. A correct offset with an incorrect `*_BASE_IDX`, or the reverse, computes the wrong absolute register address. Since all visible base indexes are `0`, the chunk relies on the MMHUB HWIP segment table at index 0 being the correct segment for these generated offsets.

## Dependencies

- Direct consumer: `sources/linux/drivers/gpu/drm/amd/amdgpu/mmhub_v1_8.c`.
- Matching field-definition header: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/mmhub/mmhub_1_8_0_sh_mask.h`.
- Register-address helpers: `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h`, especially `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, and their `_OFFSET` variants.
- RAS address table helpers: `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_ras.h`, especially `AMDGPU_RAS_REG_ENTRY` and `AMDGPU_RAS_REG_ENTRY_OFFSET`.
- Runtime base-address data: `adev->reg_offset[MMHUB_HWIP][inst][segment]`, populated outside this header by ASIC discovery/SOC15 initialization code.
- Device control state in consumers: `adev->aid_mask`, `adev->gmc`, `adev->vmhub`, SR-IOV checks, PSP register programming helpers, and RAS query/reset helpers.

## Risks And Invariants

- This is generated hardware ABI data. Editing numeric offsets, instance numbers, or base-index values can silently redirect MMIO reads/writes to unrelated registers.
- Token names are part of the API. Consumers pass names such as `regDAGB0_WRCLI_GPU_SNOOP_OVERRIDE` or `regMMEA0_CE_ERR_STATUS_LO` to macros that require the exact matching `*_BASE_IDX` symbol.
- DAGB instance stride is used programmatically by `mmhub_v1_8_init_snoop_override_regs()`. The distance between `regDAGB0_WRCLI_GPU_SNOOP_OVERRIDE` and `regDAGB1_WRCLI_GPU_SNOOP_OVERRIDE` must continue to represent the per-DAGB stride for all five instances.
- Repeated MMEA blocks must stay aligned by instance. RAS tables assume `MMEA0` through `MMEA4` each expose matching CE/UE status low/high registers.
- Gaps in offset values are not necessarily errors; they may represent reserved or undocumented hardware addresses. A validator must not require contiguous offsets across every visible block.
- Duplicate structural patterns are intentional. A de-duplication refactor would be inappropriate because the macro names themselves encode hardware instance identity.
- The include guard opens in this chunk and closes after the requested range, so this slice is not a standalone compilable header.
- Line 2466 ends on an offset macro without its paired base-index macro. Pair-completeness checks must account for the chunk boundary.

## Unresolved Cross-Chunk References

- `regPCTL0_SLICE4_CFG_DAGB_BUSY_BASE_IDX` appears immediately after this chunk on line 2467 and pairs with the final visible offset macro at line 2466.
- The remainder of the PCTL0 block after line 2466 defines additional slice deep-sleep controls and misc registers that are not visible here.
- Later chunks of this same header define MMVM/VM context, invalidation, ATC/L2TLB performance, CANE, and the closing `#endif`; those are needed for a complete per-file register-map summary.
- Field-level meanings for all registers are outside this offset header and require `mmhub_1_8_0_sh_mask.h` plus hardware documentation or generated register database context.
- Absolute MMIO addresses cannot be resolved from this chunk alone because `adev->reg_offset` population and the MMHUB segment table are external.
- The generator/source database for these offsets is not present in the chunk, so the authoritative reason for reserved gaps, block sizes, and per-block ordering remains external.
