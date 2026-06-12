# Chunk Research: chunk_cd17cd7fb881_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 24781-27135

## Scope

This chunk is a generated-style slice of the GC 9.0 shader/register mask header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, conditionals, include directives, or include-guard boundaries are visible in this range.

The range defines 2,183 `#define` entries across 166 visible comment/register headings. The macro API follows the AMD register-header convention: `REGISTER__FIELD__SHIFT` gives the field's low bit position, and `REGISTER__FIELD_MASK` gives the already-shifted bit mask. Consumers combine these with the matching register address macros, normally from `gc_9_0_offset.h`, and with AMDGPU register field helpers such as `REG_SET_FIELD` or direct mask/shift expressions.

## APIs And Data Defined

The chunk starts in the middle of `CGTS_CU8_TA_SQC_CTRL_REG`, with only the `TA_*_MASK` entries visible for that register. It then defines clock-gating/test-signal field metadata for compute units:

- `CGTS_CU8_SP1_CTRL_REG` and `CGTS_CU8_TD_TCP_CTRL_REG`.
- Full repeated blocks for `CGTS_CU9_*` through `CGTS_CU15_*`: `SP0_CTRL_REG`, `LDS_SQ_CTRL_REG`, `TA_SQC_CTRL_REG`, `SP1_CTRL_REG`, and `TD_TCP_CTRL_REG`.
- `CGTS_CU0_TCPI_CTRL_REG` through `CGTS_CU15_TCPI_CTRL_REG`.

The `CGTS_CU*_SP0/SP1/LDS_SQ/TA_SQC/TD_TCP` families use a repeated two-field 32-bit layout. The first sub-block occupies bits 0-11 and the second sub-block occupies bits 16-27. Each sub-block has a 7-bit state/value field plus override, busy override, light-sleep override, and SIMD-busy override masks. The `TCPI` family has a single low-bit TCPI field with override and busy-override masks.

The middle of the chunk defines many graphics-core clock-control registers:

- Front-end and shader/pipeline clock controls: `CGTT_SPI_CLK_CTRL`, `CGTT_PC_CLK_CTRL`, `CGTT_BCI_CLK_CTRL`, `CGTT_VGT_CLK_CTRL`, `CGTT_IA_CLK_CTRL`, `CGTT_WD_CLK_CTRL`, `CGTT_PA_CLK_CTRL`, `CGTT_SC_CLK_CTRL0`, `CGTT_SC_CLK_CTRL1`, `CGTT_SQ_CLK_CTRL`, `CGTT_SQG_CLK_CTRL`, `CGTT_SX_CLK_CTRL0` through `CGTT_SX_CLK_CTRL4`, `TD_CGTT_CTRL`, `TA_CGTT_CTRL`, `CGTT_TCPI_CLK_CTRL`, `CGTT_TCI_CLK_CTRL`, `CGTT_GDS_CLK_CTRL`, `DB_CGTT_CLK_CTRL_0`, `CB_CGTT_SCLK_CTRL`, `TCC_CGTT_SCLK_CTRL`, and `TCA_CGTT_SCLK_CTRL`.
- Command processor and runlist/control clock controls: `CGTT_CP_CLK_CTRL`, `CGTT_CPF_CLK_CTRL`, `CGTT_CPC_CLK_CTRL`, `CGTT_RLC_CLK_CTRL`, `RLC_GFX_RM_CNTL`, `RMI_CGTT_SCLK_CTRL`, and `CGTT_TCPF_CLK_CTRL`.
- A separate `gc_ea_pwrdec` address block containing `GCEA_CGTT_CLK_CTRL`.

These `CGTT`/`CGTS` definitions mostly expose `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE*`, `SOFT_OVERRIDE*`, `CORE*_OVERRIDE`, `REG_OVERRIDE`, `MGLS_OVERRIDE`, and block-specific debug/performance override fields. Several registers also include reserved or spare masks that preserve bits with no chunk-local semantic description.

The chunk then enters the `gc_utcl2_vmsharedhvdec` block and defines virtual-memory and IOMMU-related fields:

- `MC_VM_FB_SIZE_OFFSET_VF0` through `MC_VM_FB_SIZE_OFFSET_VF15`, each with `VF_FB_SIZE` in bits 0-15 and `VF_FB_OFFSET` in bits 16-31.
- `VM_IOMMU_MMIO_CNTRL_1` with `MARC_EN`.
- Four MARC aperture descriptor sets: `MC_VM_MARC_BASE_LO/HI_0` through `_3`, `MC_VM_MARC_RELOC_LO/HI_0` through `_3`, and `MC_VM_MARC_LEN_LO/HI_0` through `_3`.
- `VM_IOMMU_CONTROL_REGISTER`, `VM_IOMMU_PERFORMANCE_OPTIMIZATION_CONTROL_REGISTER`, `VM_PCIE_ATS_CNTL`, and `VM_PCIE_ATS_CNTL_VF_0` through `_15`.
- `UTCL2_CGTT_CLK_CTRL`, a UTCL2 clock-control register with delay, hysteresis, extra soft override, MGLS override, soft-stall override, and soft override fields.

At the end, the chunk starts the `gc_hypdec` address block and exposes command-processor microcode address/data field masks:

- PFP microcode address/data: `CP_HYP_PFP_UCODE_ADDR`, `CP_PFP_UCODE_ADDR`, `CP_HYP_PFP_UCODE_DATA`, and `CP_PFP_UCODE_DATA`.
- ME microcode/RAM address/data: `CP_HYP_ME_UCODE_ADDR`, `CP_ME_RAM_RADDR`, `CP_ME_RAM_WADDR`, `CP_HYP_ME_UCODE_DATA`, and `CP_ME_RAM_DATA`.
- CE microcode address start: `CP_CE_UCODE_ADDR` and `CP_HYP_CE_UCODE_ADDR`.

## Control Flow

There is no runtime control flow in this chunk. The constants participate in control flow only through external driver code that includes this header and uses the macros while constructing or decoding MMIO register values.

Typical consuming flow is:

1. A GC 9.0 source file includes `gc_9_0_offset.h` for register addresses and `gc_9_0_sh_mask.h` for field masks and shifts.
2. Driver code assembles a register value by combining selected fields, usually through token-pasting helpers or direct mask/shift operations.
3. The value is written to or read from GC, VM shared hypervisor, UTCL2, or command-processor MMIO registers.

The visible control surface is mostly power/clock management and hardware configuration rather than algorithmic logic. Clock-gating fields control whether clocks can gate, stall, or be overridden for graphics pipeline sub-blocks. VM/IOMMU fields describe virtual-function framebuffer windowing, MARC aperture translation, PCIe ATS enablement, and IOMMU/performance toggles. The `gc_hypdec` tail supports command-processor microcode/RAM upload paths by defining address and data payload widths.

## State And Data Effects

The header chunk has no mutable state and performs no reads or writes. It defines compile-time constants for mutable hardware state:

- `CGTS_CU*` fields describe per-compute-unit test/status or clock-gating override state for shader processors, LDS/SQ, TA/SQC, TD/TCPF, and TCPI blocks.
- `CGTT_*`, `*_CGTT_*`, and `*_CGTT_SCLK_CTRL` fields describe clock-gating delay, hysteresis, soft-stall, soft-override, debug, performance, MGLS, and register override controls for graphics frontend, shader, cache, color/depth, command processor, RLC, RMI, UTCL2, and graphics EA blocks.
- `RLC_GFX_RM_CNTL` exposes the `RLC_GFX_RM_VALID` bit and a large reserved mask covering bits 1-31.
- `MC_VM_FB_SIZE_OFFSET_VF*` fields describe per-virtual-function framebuffer sizing and offset packing.
- `MC_VM_MARC_*` fields describe MARC base, relocation, enable, readonly, and length fields split across low and high registers.
- `VM_IOMMU_*` fields expose IOMMU enablement, MARC enablement, and performance optimization enablement.
- `VM_PCIE_ATS_CNTL*` fields expose ATS controls: physical-function `STU` plus `ATC_ENABLE`, and virtual-function `ATC_ENABLE`.
- `CP_*_UCODE_*` and `CP_ME_RAM_*` fields expose address/data payload widths for command-processor microcode and ME RAM access.

Because the file is pure macro data, failure modes come from consumers misprogramming hardware. A wrong bit number, mask, or macro name can compile cleanly but enable the wrong override, leave clock gating disabled, corrupt VM aperture programming, or write microcode data through an unexpected address/data width.

## Dependencies

Direct GC 9.0 include users visible in this tree include:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v9_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_0.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v9.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_arcturus.c`
- `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`
- `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`

The primary local dependency is the matching offset header, `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`, which supplies `mm...` register addresses and base-index metadata. This chunk alone cannot identify absolute MMIO addresses.

The macros also depend on the AMDGPU register-helper naming contract. Token-pasting helpers expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings, so both numeric values and macro names are part of the API.

## Risks And Invariants

- Numeric fidelity is the main invariant. These are hardware contract constants, and a one-bit error can silently affect unrelated register fields.
- Macro spelling is ABI-like for in-tree driver code because helper macros derive names from register and field tokens.
- Repeated instance families must stay aligned: `CGTS_CU*` blocks, `MC_VM_FB_SIZE_OFFSET_VF0` through `_VF15`, MARC descriptor indexes 0-3, and ATS virtual-function indexes 0-15 must preserve matching layouts across instances.
- The line range starts and ends mid-context. The first visible lines are only the tail masks for `CGTS_CU8_TA_SQC_CTRL_REG`, and the last visible lines stop after `CP_HYP_CE_UCODE_ADDR`; local completeness checks must account for adjacent chunks.
- Reserved and spare masks are still significant. Consumer code may preserve or explicitly program them according to hardware guidance outside this chunk.
- Some fields are full-width payloads, such as `CP_*_UCODE_DATA` and `CP_ME_RAM_DATA` with `0xFFFFFFFFL`; consumers must not treat every macro in this range as a narrow bit flag.
- Clock-gating override fields are high-risk for power and stability. Accidentally setting `REG_OVERRIDE`, `SOFT_OVERRIDE*`, or `SOFT_STALL_OVERRIDE*` fields can defeat hardware-managed gating or force clocks/stalls unexpectedly.
- VM, MARC, IOMMU, and ATS fields are high-risk for address translation. Incorrect masks can create wrong virtual-function framebuffer windows, wrong MARC ranges, or incorrect address-translation-cache enablement.

## Unresolved Cross-Chunk References

- Lines before 24781 contain the heading and shift definitions for `CGTS_CU8_TA_SQC_CTRL_REG`, including the `SQC` half of that two-field register. This chunk starts only at the remaining `TA` mask definitions.
- Lines after 27135 continue the `gc_hypdec` command-processor microcode/register block. The mask/data definitions for subsequent CE, MEC, and other CP microcode registers are outside this chunk.
- The full header's include guard, earlier address blocks, later address blocks, and closing `#endif` are outside the requested range.
- Register address definitions and base-index metadata are outside this file in `gc_9_0_offset.h`; this chunk only provides field layout.
- The authoritative generation source for these hardware constants is not visible here. Manual validation against ASIC register databases or sibling generated headers would be a cross-chunk or external task.
- Runtime programming sequences for clock gating, VM/IOMMU setup, ATS configuration, and command-processor microcode upload are outside this chunk in GC/GMC/GFXHUB/AMDKFD/PowerPlay source files.
