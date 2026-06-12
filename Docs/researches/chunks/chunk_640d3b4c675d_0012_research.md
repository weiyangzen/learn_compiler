# Chunk Research: chunk_640d3b4c675d_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 27143-29699

## Scope

This chunk is a middle slice of the generated GC 9.1 shader/register mask header. It contains C preprocessor definitions only: no functions, structs, enums, include directives, executable statements, or include-guard boundaries are visible in this range.

The chunk exports 2,154 `#define` entries across 388 register-name prefixes. The convention is the AMD generated-register-header convention: `REGISTER__FIELD__SHIFT` gives the field low-bit position and `REGISTER__FIELD_MASK` gives the packed mask. Consumers pair these field macros with matching register address macros, mainly from `gc_9_1_offset.h`, and with AMDGPU/SOC15 register helpers.

The requested range starts mid-register at `CGTT_IA_CLK_CTRL` and ends mid-register at `SQ_WAVE_HW_ID`, so chunk-local completeness checks must account for fields immediately outside the range.

## APIs And Data Defined

The visible macro API falls into several large groups.

Clock gating and power-control fields:

- The chunk begins inside `CGTT_IA_CLK_CTRL`, then defines complete clock-gating control layouts for `CGTT_WD_CLK_CTRL`, `CGTT_PA_CLK_CTRL`, `CGTT_SC_CLK_CTRL0`, `CGTT_SC_CLK_CTRL1`, `CGTT_SQ_CLK_CTRL`, `CGTT_SQG_CLK_CTRL`, `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`, `SQ_POWER_THROTTLE`, `SQ_POWER_THROTTLE2`, `CGTT_SX_CLK_CTRL0` through `CGTT_SX_CLK_CTRL4`, `TD_CGTT_CTRL`, `TA_CGTT_CTRL`, `CGTT_TCPI_CLK_CTRL`, `CGTT_TCI_CLK_CTRL`, `CGTT_GDS_CLK_CTRL`, `DB_CGTT_CLK_CTRL_0`, `CB_CGTT_SCLK_CTRL`, `TCC_CGTT_SCLK_CTRL`, `TCA_CGTT_SCLK_CTRL`, `CGTT_CP_CLK_CTRL`, `CGTT_CPF_CLK_CTRL`, `CGTT_CPC_CLK_CTRL`, `RLC_PWR_CTRL`, `CGTT_RLC_CLK_CTRL`, `RLC_GFX_RM_CNTL`, `RMI_CGTT_SCLK_CTRL`, `CGTT_TCPF_CLK_CTRL`, `GCEA_CGTT_CLK_CTRL`, and `UTCL2_CGTT_CLK_CTRL`.
- These layouts are mostly `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE*`, `SOFT_OVERRIDE*`, `PERF_ENABLE`, and block-specific override bits such as `REG_OVERRIDE`, `CORE_OVERRIDE`, `TESS_OVERRIDE`, `PRIMGEN_OVERRIDE`, `PBB_*`, `PFF_ZFF_MEM_*`, `RBIU_INPUT_OVERRIDE`, `RLC_CGCG_OVERRIDE`, and `RLC_SRAM_CGCG_OVERRIDE`.

Virtualization, VM, and hypervisor-related fields:

- In `addressBlock: gc_utcl2_vmsharedhvdec`, the chunk defines `MC_VM_FB_SIZE_OFFSET_VF0` through `MC_VM_FB_SIZE_OFFSET_VF15`, IOMMU and PCIe ATS controls, MARC base/relocation/length low/high registers, and per-VF ATS controls `VM_PCIE_ATS_CNTL_VF_0` through `VM_PCIE_ATS_CNTL_VF_15`.
- In `addressBlock: gc_hypdec`, the chunk defines CP/RLC microcode indirect address/data fields for PFP, ME, CE, MEC1, MEC2, and GPM, plus GRBM save/restore select/data and CAM fields.
- The RLC IOV block includes `RLC_GPU_IOV_VF_ENABLE`, `RLC_GFX_RM_CNTL_ADJ`, `RLC_GPU_IOV_CFG_REG1/2/6/8`, VM busy status, scheduler block and scheduler data registers, active function ID, scratch and ucode address/data, timer interrupt/control/status, VF doorbell status/set/clear, VF mask, hypervisor semaphores, RLC clock control, F32 control/reset, SDMA0/SDMA1 status and busy status, SMU/RLC response registers, virtual reset request, interrupt disable, and interrupt force.

Clock activity counter and power-estimation fields:

- `addressBlock: gccacind` begins with `GC_CAC_CNTL`, `GC_CAC_OVR_SEL`, and `GC_CAC_OVR_VAL`.
- The chunk defines many `GC_CAC_WEIGHT_*` two-signal weight registers, including BCI, CB, CP, DB, GDS, IA, LDS, PA, PC, SC, SPI, SQ, SX, SXRB, TA, TCC, TCP, TD, VGT, WD, CU, PG, UTCL2_ATCL2, UTCL2_ROUTER, UTCL2_VML2, UTCL2_WALKER, EA, and RMI groups.
- It defines many `GC_CAC_ACC_*` accumulator registers. Most are full 32-bit `ACCUMULATOR_31_0` fields; SQ accumulator registers are split into lower 32-bit and upper 8-bit pieces.
- It defines `GC_CAC_OVRD_*` override-select/value registers for the same broad set of functional blocks.
- `addressBlock: secacind` provides the smaller shader-engine CAC set: `SE_CAC_CNTL`, `SE_CAC_OVR_SEL`, and `SE_CAC_OVR_VAL`.

SQ debug and wave-state fields:

- `addressBlock: sqind` starts near the end of this chunk. It defines `SQ_DEBUG_STS_GLOBAL`, `SQ_DEBUG_STS_GLOBAL2`, `SQ_DEBUG_STS_GLOBAL3`, and `SQ_DEBUG_STS_LOCAL` FIFO, busy, interrupt, and wave-level fields.
- `SQ_WAVE_MODE` exposes wave floating-point mode, denorm/rounding, DX10 clamp, IEEE, LOD clamp, exception enable, FP16 overflow, POPS packer, performance-disable, GPR index enable, VSKIP, and CSP fields.
- `SQ_WAVE_STATUS` exposes wave condition/status flags such as `SCC`, priorities, privilege/trap/ttrace state, export readiness, `EXECZ`, `VCCZ`, thread-group/barrier/halt/trap flags, validity, ECC error, skip/must-export, performance enable, replay, and fatal halt.
- `SQ_WAVE_TRAPSTS` exposes exception, save-context, illegal-instruction, high exception bits, exception-cycle, XNACK error, and DP-rate fields.
- The chunk ends after the first three `SQ_WAVE_HW_ID` mask definitions, so the complete hardware-ID field layout continues outside the requested range.

## Control Flow

There is no runtime control flow in this chunk. The file contributes compile-time constants that affect control flow indirectly when consumer code builds register values, decodes hardware state, or selects fields with token-pasting helper macros.

Typical usage is:

1. A GC 9.1 consumer includes the matching offset header for `mm...` or `ix...` register identifiers and this mask header for field metadata.
2. Driver code uses AMDGPU helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_SOC15`, `RREG32_SOC15`, or related indirect-register helpers.
3. The helper expands the selected `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names to pack or unpack bitfields.

Within this chunk, the described runtime flows are hardware-control flows rather than C control flow: enabling or forcing clock-gating behavior, programming virtualization and VM/ATS/IOMMU fields, addressing CP/RLC microcode windows, reading or controlling RLC IOV scheduler/doorbell/reset state, selecting CAC counters, and decoding SQ wave/debug status.

## State And Data Effects

The chunk itself is immutable preprocessor data and has no local memory or persistent state. The state represented by the constants is GPU hardware state:

- CGTT and SQ power throttle registers affect graphics block clock gating, stall overrides, clock-on/off timing, and performance-related clock behavior.
- VM/IOV and hypervisor registers affect virtual-function memory aperture layout, ATS/IOMMU behavior, RLC scheduling metadata, doorbell state, interrupt forcing/disabling, virtual reset requests, and microcode/scratch indirect windows.
- CAC registers affect selection, weighting, overriding, and reading of graphics activity counters used for power or activity estimation.
- SQ debug and wave registers expose live shader queue state, wave mode, wave status, trap status, and hardware wave identity.

Incorrect values in this header would not corrupt memory in this file, but they can cause consumers to write or interpret the wrong hardware bits. That can lead to power-management faults, broken SR-IOV or virtualization behavior, invalid microcode access, incorrect performance/power accounting, or misleading wave-debug dumps.

## Dependencies

- The field macros depend on matching register-address definitions from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_offset.h`; for example, that file supplies offsets for `mmCGTT_IA_CLK_CTRL`, `mmRLC_GPU_IOV_CFG_REG1`, `ixGC_CAC_CNTL`, `ixSQ_WAVE_STATUS`, and `ixSQ_WAVE_HW_ID`.
- Consumers depend on common AMDGPU register helper macros and naming conventions. The exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings are part of the API because helpers commonly construct these macro names from register and field tokens.
- A repository search in this subset found a direct include of `gc/gc_9_1_offset.h` in `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v10_0.c`, but no direct include of `gc/gc_9_1_sh_mask.h` in the searched C/H files. The mask header may still be part of the generated ASIC register API consumed by build variants, external generated code, or paths outside the limited direct-reference set.
- These constants are ASIC-specific. Similar families appear in other generated GC headers, but GC 9.1 values must not be inferred from GC 9.2, 9.4, 10.x, 11.x, or 12.x headers without checking the generated source data.

## Risks And Invariants

- Numeric fidelity is the core invariant. A one-bit shift or mask error silently targets a different hardware field.
- Macro names are ABI-like source API. Renaming a register or field macro can break token-pasting helpers even when the numeric value is unchanged.
- Repeated instance blocks must remain aligned. VF ranges, MARC instances, ATS VF controls, CAC weight/accumulator arrays, and SQ accumulator lower/upper pairs rely on exact suffix numbering.
- Reserved, spare, and unused masks are still significant. Consumers may use them to preserve fields in read-modify-write sequences or to document bits that must not be changed.
- Many fields are full 32-bit payloads (`DATA`, `ADDR`, `ACCUMULATOR_31_0`, `STATUS`, response, interrupt force/disable, scheduler data). Consumers must not assume all macros describe narrow packed fields.
- Clock-gating fields often follow repeated bit positions, but not all registers expose the same override count or labels. Copying a layout between CGTT registers can compile while targeting nonexistent or block-specific bits.
- SQ wave state fields describe debug/status semantics. Treating status bits as writable control bits, or using GC 9.1 wave masks for another generation with split HW-ID registers, risks invalid debug output or register access errors.
- The source is generated-style hardware contract data. Manual edits risk diverging from the authoritative register database and from the matching offset header.

## Unresolved Cross-Chunk References

- Lines 27138-27142, immediately before this chunk, contain the `CGTT_IA_CLK_CTRL` heading and the first shift definitions: `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE7`, and `SOFT_STALL_OVERRIDE6`. This chunk starts at `SOFT_STALL_OVERRIDE5__SHIFT`, so the full `CGTT_IA_CLK_CTRL` layout is split across chunks.
- Lines 29700-29707, immediately after this chunk, complete `SQ_WAVE_HW_ID` with masks for `CU_ID`, `SH_ID`, `SE_ID`, `TG_ID`, `VM_ID`, `QUEUE_ID`, `STATE_ID`, and `ME_ID`. This chunk includes all HW-ID shifts but only the first three masks.
- The full header prologue, include guard, earlier register families, later SQ wave allocation/debug families, and closing `#endif` are outside this range.
- Absolute register addresses and base-index values are not in this chunk; they must be resolved through `gc_9_1_offset.h`.
- Runtime programming paths for clock gating, virtualization, CAC setup, and SQ wave debug dumps are outside this chunk. The visible definitions only describe field layouts, not when or why the driver accesses those registers.
