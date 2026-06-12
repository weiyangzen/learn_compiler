# Chunk Research: chunk_1dfbe712ec10_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_sh_mask.h`
Line range: 17363-19708

## Scope

This chunk is a middle slice of the generated GC 9.4.2 shift/mask header for AMDGPU. It is data-only C preprocessor content: 2,182 visible `#define` lines, with 1,095 `__SHIFT` macros and 1,089 `_MASK` macros. The line range starts inside the `DB_PERFCOUNTER0_SELECT` definition, after its shift macros, and ends inside the `CGTT_SX_CLK_CTRL4` definition, before its mask macros.

The visible blocks cover depth-buffer performance counter selectors, RLC streaming performance monitor controls, RLC perf counter and GPU IOV perf counter controls, RMI performance counter controls, and the beginning of the `gc_pwrdec` address block. The `gc_pwrdec` portion defines clock/power gating test/status fields for shader/CU sub-blocks, TCC disable bitmaps, per-CU SP/LDS/SQ/TA/SQC/TCPI controls for CU0-CU15, graphics clock gating controls for SPI/PC/BCI/PA/SC/SQG/SX, and SQ clock/power throttle controls.

## APIs And Data Defined

- The API surface is preprocessor macros named like `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift macros give the bit position of a hardware register field. Mask macros give the bitmask of that field in a 32-bit register value.
- These macros are intended to be paired with same-named register offset macros in `gc_9_4_2_offset.h` and with AMDGPU helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15`, `SOC15_REG_FIELD`, and `SOC15_REG_OFFSET`.
- `DB_PERFCOUNTER*_SELECT` and `DB_PERFCOUNTER*_SELECT1` expose depth-buffer performance counter event selection, counter mode, and perf mode fields. The chunk begins with only the mask half of `DB_PERFCOUNTER0_SELECT`, then includes complete DB counter selector definitions for counters 0 select1, 1, 1 select1, 2, and 3.
- `RLC_SPM_*` defines streaming performance monitor configuration fields: ring mode, sample interval, ring base low/high, ring size, segment size, SE/global mux select address/data, ring read pointer, segment threshold, per-block sample delays, maximum sample delay, and core1 segment sizing for SE4-SE7.
- `RLC_PERFMON_*`, `RLC_PERFCOUNTER*_SELECT`, and `RLC_GPU_IOV_PERF_CNT_*` define RLC perfmon clock/state/select fields plus virtual-function/counter-id address selectors and narrow data fields for GPU IOV performance counters.
- `RMI_PERFCOUNTER*` and `RMI_PERF_COUNTER_CNTL` define RMI perf event selectors and control fields including transaction/event/TC enable selectors, event-window masks, CID/VMID, burst threshold, soft reset, and SPM selection.
- `CGTS_SM_CTRL_REG`, `CGTS_RD_CTRL_REG`, and `CGTS_RD_REG` describe clock-gating test/status sequencing and readback fields. The related `CGTS_TCC_DISABLE*` and `CGTS_USER_TCC_DISABLE*` macros expose high-half TCC disable bitmaps.
- The repeated `CGTS_CU<n>_*_CTRL_REG` macros define per-CU control bits for SP0, LDS/SQ, TA/SQC, SP1, and TCPI paths. Common fields include status value bits, override bits, busy override fields, light-sleep override bits, and SIMD-busy override bits.
- `CGTT_*_CLK_CTRL`, `SQ_*_CLK_CTRL`, and `SQ_POWER_THROTTLE*` describe graphics clock gating delays, stall overrides, soft clock overrides, force-CU-on bitmaps, and SQ power throttle parameters.

## Control Flow

There is no runtime control flow in this header chunk. It has no functions, branches, loops, inline helpers, structs, or storage definitions.

Downstream control flow is indirect:

1. GC 9.4.2 code includes `gc/gc_9_4_2_offset.h` and this `gc/gc_9_4_2_sh_mask.h` header.
2. Register helpers paste `reg` and `field` tokens into names such as `reg##__##field##_MASK` and `reg##__##field##__SHIFT`.
3. Callers use those generated constants to construct values for MMIO reads, writes, read-modify-writes, golden settings, debug setup, RAS tables, performance monitor programming, or clock/power gating configuration.
4. A wrong mask or shift in this chunk can alter which hardware field a later register operation touches, even though this chunk itself never executes.

The direct GC 9.4.2 include sites visible in this tree are `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` and `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`.

## State And Data Effects

- The chunk itself is immutable compile-time data and performs no hardware access.
- Consumers may use these constants to modify RLC SPM state, RLC/RMI/DB performance counter selection state, GPU IOV perf counter addressing/data state, pwrdec clock-gating state, per-CU test/override state, TCC disable state, SQ force-on state, and SQ power throttling state.
- Many fields are reserved masks. Consumers should preserve reserved bits unless hardware documentation or generated golden settings explicitly say otherwise.
- The per-CU `CGTS_CU0` through `CGTS_CU15` definitions encode a regular register shape. Software that loops over CU instances can depend on matching field layout across instances, but must still use the correct per-register offset from the paired offset header.
- `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, and `SQ_LDS_CLK_CTRL` split `FORCE_CU_ON` bitmaps into SH0 low 16 bits and SH1 high 16 bits. Treating them as a single unshifted CU mask would write the wrong shader-half field.

## Dependencies

- Paired register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_2_offset.h`; this chunk only defines field positions and masks, not register addresses.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu.h` defines generic field helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, and `WREG32_FIELD`.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15_common.h` defines SOC15 register address and field helper macros such as `SOC15_REG_OFFSET`, `WREG32_FIELD15`, and related forms.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_2.c` includes this header for Aldebaran/GC 9.4.2 graphics support and related RAS/golden-setting logic.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c` includes this header for KFD/debug-facing Aldebaran support.
- Similar generated GC/GCA shift-mask headers contain related macro families, but this file is the GC 9.4.2 contract and should not be blindly synchronized with another ASIC version.

## Risks And Invariants

- Exact macro names are part of the API. Token-pasting helpers require the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- Mask/shift pairs must agree. For example, a field shifted by `0x10` should have a mask occupying the corresponding high-half bits; mismatches compile cleanly but corrupt downstream field encoding.
- Some registers in this chunk are intentionally repetitive. A deduplication or generation repair pass must not collapse per-CU or per-clock-control definitions just because the field layouts are similar.
- The chunk has boundary-incomplete registers. `DB_PERFCOUNTER0_SELECT` is missing its shift definitions from the previous chunk, and `CGTT_SX_CLK_CTRL4` is missing most masks from the next chunk.
- Reserved fields are visible and sometimes wide, such as upper bits in sample-delay registers or TCPI control registers. Writing nonzero reserved bits can be a hardware compatibility risk.
- The RMI perf selector masks are 9-bit event fields (`0x000001FFL`/`0x0007FC00L`), while DB selector masks in this chunk are 10-bit event fields (`0x000003FFL`/`0x000FFC00L`). Reusing event packing code across blocks must account for that width difference.
- Clock-gating override registers contain both stall override and soft override fields. Confusing those similarly named fields can force clocks on/off incorrectly or mask busy/stall behavior.
- `CGTT_SX_CLK_CTRL0` has a visible `SOFT_OVERRIDE7` field, while `CGTT_SX_CLK_CTRL1` through the visible part of `CGTT_SX_CLK_CTRL4` expose `SOFT_OVERRIDE6` down to lower indices. Instance-specific gaps must be preserved.

## Unresolved Cross-Chunk References

- Lines before 17363 contain the `DB_PERFCOUNTER0_SELECT` comment and its `PERF_SEL`, `PERF_SEL1`, `CNTR_MODE`, `PERF_MODE1`, and `PERF_MODE` shift macros.
- Lines after 19708 contain the rest of `CGTT_SX_CLK_CTRL4`, including `SOFT_OVERRIDE4` through `SOFT_OVERRIDE0` shifts and all visible masks for that register, then the next register block beginning with `TD_CGTT_CTRL`.
- The matching `gc_9_4_2_offset.h` register addresses are outside this chunk, so absolute MMIO addresses cannot be derived here.
- Field value meanings, legal enumerations, reset values, and side effects are not encoded in this header and must come from hardware documentation, generated register databases, or consuming driver code.
- Runtime sequencing for safe RLC SPM setup, performance counter programming, GPU IOV perf counter access, CU clock/power override writes, and TCC disable writes lives outside this generated header.
