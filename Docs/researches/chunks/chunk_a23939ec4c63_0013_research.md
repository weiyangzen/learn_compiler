# Chunk Research: chunk_a23939ec4c63_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 29471-31649

## Scope

This chunk is the final slice of the generated AMD GC 9.4.3 shader-mask header. It contains C preprocessor constants for register field bit shifts and bit masks, followed by the file-closing `#endif` at line 31649. The range is data-only header content: there are no functions, structs, enums, inline helpers, executable statements, or runtime branches.

The chunk starts in the middle of the `CGTS_CU10_TCPI_CTRL_REG` field block, after its `TCPI` and `TCPI_OVERRIDE` shift definitions from the previous chunk. It then completes the CU10 TCPI masks, covers complete TCPI blocks for CUs 11 through 15, a large group of clock-gating and clock-throttle registers, several hypervisor/IOV/VM register address blocks, PSP security/debug blocks, and the final `sqind` wave/debug/interrupt-word register fields.

Within lines 29471-31649, there are 1,914 visible `#define` lines and 253 comment/address-block marker lines. Most register blocks follow the generated pattern `<REGISTER>__<FIELD>__SHIFT` plus `<REGISTER>__<FIELD>_MASK`.

## APIs And Data Defined

- The public API surface is a generated macro set. Downstream code includes this header and refers to constants by exact macro names such as `CGTT_SPI_PS_CLK_CTRL__ON_DELAY__SHIFT`, `RLC_GPU_IOV_VF_ENABLE__VF_ENABLE_MASK`, or `SQ_WAVE_STATUS__HALT_MASK`.
- Shift macros encode bit positions as hexadecimal integers. Mask macros encode the corresponding bit ranges as hexadecimal constants with an `L` suffix.
- The visible field constants target 32-bit hardware register values. Many full-width data fields use `0xFFFFFFFFL`; narrower fields use masks such as `0x0000007FL`, `0xFFFF0000L`, or `0x80000000L`.
- The range exposes no callable functions. Its "API" is entirely compile-time symbol names consumed by AMDGPU register helper macros, token-pasting field encoders, direct read/modify/write code, and debug or virtualization paths.

Major register families visible in this chunk:

- Compute-unit TCPI clock state: the tail of `CGTS_CU10_TCPI_CTRL_REG` plus complete `CGTS_CU11_TCPI_CTRL_REG` through `CGTS_CU15_TCPI_CTRL_REG`. These define `TCPI`, override, busy override, light-sleep override, SIMD-busy override, and reserved-bit fields.
- Graphics clock-gating controls: `CGTT_SPI_PS_CLK_CTRL`, `CGTT_SPIS_CLK_CTRL`, `CGTX_SPI_DEBUG_CLK_CTRL`, `CGTT_SPI_CLK_CTRL`, `CGTT_PC_CLK_CTRL`, `CGTT_BCI_CLK_CTRL`, `CGTT_VGT_CLK_CTRL`, `CGTT_IA_CLK_CTRL`, `CGTT_WD_CLK_CTRL`, `CGTT_PA_CLK_CTRL`, `CGTT_SC_CLK_CTRL0/1/2`, `CGTT_SQ_CLK_CTRL`, `CGTT_SQG_CLK_CTRL`, `SQ_ALU_CLK_CTRL`, `SQ_TEX_CLK_CTRL`, `SQ_LDS_CLK_CTRL`, `SQ_POWER_THROTTLE`, `SQ_POWER_THROTTLE2`, `TD_CGTT_CTRL`, `TA_CGTT_CTRL`, `CGTT_TCPI_CLK_CTRL`, `TCX_CGTT_SCLK_CTRL`, `DB_CGTT_CLK_CTRL_0`, `CB_CGTT_SCLK_CTRL`, `TCC_CGTT_SCLK_CTRL`, `TCC_CGTT_SCLK_CTRL2/3`, `TCA_CGTT_SCLK_CTRL`, `CGTT_CP_CLK_CTRL`, `CGTT_CPC_CLK_CTRL`, `CGTT_RLC_CLK_CTRL`, `RLC_GFX_RM_CNTL`, `RMI_CGTT_SCLK_CTRL`, and `CGTT_TCPF_CLK_CTRL`.
- `xcd0_gc_hypdec` command processor and RLC hypervisor registers: CP microcode address/data/checksum registers for PFP, ME, CE, MEC1, and MEC2; `CP_HYP_XCP_CTL`; RLC GPM microcode address/data; GRBM SR select/data registers; MCM address; GPU IOV VF enable/config/timer/doorbell/mask/semaphore/clock registers; scheduler and active-function fields; IOV microcode and scratch access; F32 controls; SDMA0 through SDMA7 status and busy-status registers; SMU/RLC response and IOV interrupt force/disable registers.
- `xcd0_gc_utcl2_vmsharedhvdec` VM and peer-memory controls: `MC_VM_FB_SIZE_OFFSET_VF0` through `MC_VM_FB_SIZE_OFFSET_VF15`, MARC base/relocation/length low and high registers, `VM_IOMMU_CONTROL_REGISTER`, `VM_IOMMU_PERFORMANCE_OPTIMIZATION_CONTROL_REGISTER`, `VM_PCIE_ATS_CNTL`, `VM_PCIE_ATS_CNTL_VF_0` through `VM_PCIE_ATS_CNTL_VF_15`, `MC_SHARED_ACTIVE_FCN_ID`, and `MC_VM_XGMI_GPUIOV_ENABLE`.
- `xcd0_gc_pspdec` security/debug registers: `CPG_PSP_DEBUG`, `CPC_PSP_DEBUG`, `CP_PSP_XCP_CTL`, `GRBM_SEC_CNTL`, `GRBM_IOV_ERROR_FIFO_DATA`, `GRBM_DSM_BYPASS`, CAM index/data registers for normal and hypervisor paths, and `RLC_FWL_FIRST_VIOL_ADDR`.
- `sqind` shader queue indirect/debug registers: local SQ debug status/control, wave validity, wave mode/status/trap status/hardware ID/allocation/IB state/debug registers, wave PC/instruction/TTMP/M0/EXEC fields, and interrupt-word encodings for auto, common, and wave contexts.

Several comment-only register names appear in the `sqind` section without fields in this chunk: `SQ_PERF_SNAPSHOT_DATA`, `SQ_PERF_SNAPSHOT_DATA1`, `SQ_PERF_SNAPSHOT_PC_LO`, and `SQ_PERF_SNAPSHOT_PC_HI`. These markers are still part of the generated register map context, but no field macros are emitted locally for them.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time and downstream:

1. AMDGPU GC 9.4.3 code includes this generated mask header with the matching offset/header set.
2. Driver code or register helper macros select a register field by name.
3. The selected `__SHIFT` and `_MASK` constants are used to encode a field value into a 32-bit register word, clear/update an existing field, or decode hardware state read back from a register.
4. The resulting values are sent to the GPU through MMIO, command packets, firmware-facing paths, virtualization state management, debug reads, or wave inspection paths outside this file.

If a macro in this chunk is wrong, C control flow in consumers usually remains unchanged. The failure mode is indirect: the driver compiles but writes, tests, or decodes the wrong hardware bits.

## State And Data Effects

- This chunk has no mutable software state. It only defines compile-time integer constants.
- The constants describe hardware state domains that can become mutable when consumers write registers using these masks.
- The clock-gating blocks affect how individual graphics front-end, shader, texture/cache, render-backend, command-processor, RLC, and TCPI clock domains are delayed, stalled, overridden, or force-enabled. Fields such as `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE*`, `GRP*_OVERRIDE`, `REG_OVERRIDE`, `CLKON`, `CLKOFF`, and `*_CLKON_OVERRIDDEN` indicate both policy and status/control bits.
- The hypervisor/IOV blocks describe state for virtual functions, PF/VF doorbells, VM busy reporting, scheduling, active function IDs, virtual reset requests, SDMA save/preempt/restore status, scratch/ucode access windows, and semaphore client IDs.
- The VM shared-hypervisor block describes per-VF framebuffer size/offset windows, MARC base/relocation/length apertures, IOMMU enable/performance bits, PCIe ATS enablement, active VF identification, and XGMI GPUIOV PF/VF enable masks.
- The PSP/security block describes privilege/VMID violation controls, physical XCC identity, GRBM debug enable, IOV error FIFO layout, CAM remapping fields, DSM bypass, and first firewall-violation address/status fields.
- The SQ indirect block describes wavefront debug and execution state: mode bits, trap status, hardware coordinates, queue/VM identity, GPR/LDS allocation, instruction-buffer counters, PC/instruction data, temporary registers, EXEC masks, and interrupt packet layout.

## Dependencies

- The chunk depends on the C preprocessor and on inclusion from AMDGPU GC 9.4.3 sources. No local declarations are usable without being included into C translation units.
- It is paired with the corresponding GC 9.4.3 register offset/address headers, especially the matching `gc_9_4_3_offset.h` family in the same ASIC register tree. This chunk supplies field layout, not register addresses.
- Consumers typically depend on AMD register helper macros that paste register and field tokens into `__SHIFT` and `_MASK` names, plus read/modify/write helpers that expect masks to be unshifted field masks in the final register position.
- Hardware semantics are external to this header and come from AMD's generated register database or hardware specification. This file encodes numeric positions and masks but does not explain legal values, side effects, privilege requirements, or reset behavior.
- Address-block comments such as `xcd0_gc_hypdec`, `xcd0_gc_utcl2_vmsharedhvdec`, `xcd0_gc_pspdec`, and `sqind` are integration hints for register space ownership and access path, but the actual routing/access methods are outside this chunk.

## Risks And Invariants

- Macro spelling is part of the ABI between generated headers and driver code. Token-pasting consumers require exact register names, field names, double-underscore placement, and suffixes.
- Shift/mask pairs must stay consistent. A single-bit mismatch can silently corrupt clock gating, virtualization scheduling, VM apertures, security/debug controls, or wavefront debug reads.
- Repeated VF and SDMA instance blocks are particularly copy-sensitive. `MC_VM_FB_SIZE_OFFSET_VF0` through `VF15`, `VM_PCIE_ATS_CNTL_VF_0` through `VF_15`, `MC_VM_XGMI_GPUIOV_ENABLE__ENABLE_VF*`, and `RLC_GPU_IOV_SDMA0_STATUS` through `SDMA7_STATUS` must remain instance-aligned.
- Many fields are reserved or high-bit control/status fields. Consumers should preserve reserved bits according to the hardware programming guide rather than treating every generated mask as safe to write.
- The clock-gating registers contain negative and override-style controls. Misinterpreting `SOFT_STALL_OVERRIDE*`, `GRP*_OVERRIDE`, `*_CLKON_OVERRIDDEN`, or throttle fields as ordinary enables can cause power-management, hang-detection, or performance problems.
- Hypervisor, PSP, firewall, IOV, and VM fields have elevated security and isolation implications. Incorrect masks in these blocks can expose the wrong VF/PF state, mis-handle doorbells, misreport active function IDs, or decode violation data incorrectly.
- Wave debug/status fields expose live execution context. Wrong masks can make debug, trap handling, profiling, or postmortem diagnostics misleading even when normal rendering/compute paths still run.
- Because this is generated content, manual edits are high risk. Regeneration from the authoritative register specification is safer than local hand changes.

## Unresolved Cross-Chunk References

- Lines before 29471 contain the start of `CGTS_CU10_TCPI_CTRL_REG`, including at least the block comment and early shift macros for `TCPI` and `TCPI_OVERRIDE`. This chunk only sees the later CU10 shifts and masks.
- Earlier chunks contain the include guard opening, file-level license/provenance, and the preceding GC 9.4.3 register families. This chunk only observes the closing `#endif` at line 31649.
- No lines follow this chunk; line 31649 is the end of `gc_9_4_3_sh_mask.h`.
- The matching offset headers and all C source files that program these fields are outside this chunk, so this report cannot verify which macros are actively used or whether any visible comment-only registers intentionally have no field macros.
- The hardware register specification and generator inputs are not present here, so legal values, reset values, access permissions, and side effects for reserved, security, IOV, and wave-debug fields remain external.
