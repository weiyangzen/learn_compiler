# Chunk Research: chunk_cad84ef641f9_0005

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`
Line range: 9944-12094

## Scope

This chunk is the final register-offset portion of the generated-style GC 11.0.3 ASIC header. It contains only preprocessor constants and address-block comments: no C functions, structs, enums, storage definitions, or executable logic.

Within this line range there are 2,079 `#define` entries: 1,217 register/index offset symbols plus 862 companion `_BASE_IDX` symbols. Most direct MMIO-style `reg*` offsets in this chunk use `_BASE_IDX 1`; the later indirect `ix*` namespaces do not define companion base-index macros.

The range starts inside the previous chunk's `gc_grtavfs_grtavfs_dec` address block, then defines complete blocks for:

- `gc_grtavfs_se_grtavfs_dec`, base `0x3ad00`
- `gc_grtavfsdec`, base `0x3ac00`
- `gc_hypdec`, base `0x3e000`
- `gc_cphypdec`, base `0x3e000`
- `gc_grbm_hypdec`, base `0x3e800`
- `gc_gcvmsharedhvdec`, base `0x3ea00`
- `gc_rlcdec`, base `0x3b000`
- `gc_rlcsdec`, base `0x3b980`
- `gc_pfvfdec_rlc`, base `0x2a600`
- `gc_pwrdec`, base `0x3c000`
- `gc_pspdec`, base `0x3f000`
- `gc_gfx_imu_gfx_imudec`, base `0x38000`
- `gc_gfx_imu_gfx_imu_pspdec`, base `0x3fe00`
- `gccacind`, `secacind`, `grtavfsind`, and `sqind`, all declared with base `0x0` because they are indirect index namespaces

## API Surface

The API exposed by this chunk is the macro namespace consumed by AMDGPU GC 11.0.3 driver code and associated generated mask/shift headers. Callers are expected to use names such as `regRLC_CNTL`, `regRLC_CNTL_BASE_IDX`, `regGFX_IMU_C2PMSG_0`, or `ixSQ_WAVE_STATUS` when constructing register accesses through AMDGPU register helpers.

Major public macro groups:

- GRTAVFS direct and SE register windows: `regGRTAVFS_*`, `regGRTAVFS_SE_*`, and `regRTAVFS_*` expose RTAVFS register-address/data/control/status, target frequency/voltage, soft reset, power-state-machine, and clock-control offsets.
- Hypervisor and virtualization-facing registers: `regRLC_GPU_IOV_*`, `regRLC_HYP_*`, `regRLC_RLCV_*`, `regRLC_GPU_IOV_SDMA*_STATUS`, and `regRLC_GPU_IOV_SDMA*_BUSY_STATUS` expose GPU IOV scheduling, VF enable/mask/status, doorbell, interrupt, scratch, firmware checksum, SRAM/IRAM/DRAM, and SDMA status offsets.
- Command processor hypervisor aliases: `regCP_HYP_*`, `regCP_PFP_*`, `regCP_ME_*`, `regCP_MEC_*`, `regCP_MES_*`, and RS64/MEC base-bound pairs expose microcode address/data/checksum and instruction/data base/bound registers. Several names intentionally alias the same numeric offset, for example hypervisor and non-hypervisor names for PFP/ME/MEC ucode access.
- GRBM and VM shared hypervisor registers: `regGRBM_*` and `regGCMC_VM_FB_SIZE_OFFSET_VF0` through `VF15` expose security-remap/cookie/CAM-style access and per-VF framebuffer size offset registers.
- RLC primary block: `regRLC_*` under `gc_rlcdec` covers RLC control/status, timers, interrupts, clock counters, doorbells, power-gating and clock-gating controls, WGP status, SERDES, GPM/SRM/SPM, general scratch registers, residency counters, IH client status, XT core, SMU command mailbox, and IMU bootload/reset-vector offsets.
- RLC secure/RLCS block: `regRLC_RLCS_*` covers RLCS decode start/end, exception registers, CG/DS/IOV status, bootload state, power-brake controls, general and auxiliary registers, GCR data/status, IMU/RLC message registers, telemetry, and the RLCS-specific decode end marker.
- PF/VF RLC block: `gc_pfvfdec_rlc` exposes a smaller PF/VF-facing subset including `regRLC_SAFE_MODE`, SPM registers, CSIB address/length, CP scheduler/EOF interrupt registers, and spare interrupt registers.
- Power/clock block: `gc_pwrdec` exposes `regCGTT_*`, `regICG_*`, `regSQ_*_CLK_CTRL`, `regTA_CGTT_CTRL`, `regDB_CGTT_CLK_CTRL_0`, `regCB_CGTT_SCLK_CTRL`, and related GL/CH/GUS clock-gating controls.
- PSP-visible block: `gc_pspdec` exposes CP DM index address/data pairs, CPG/CPC PSP debug registers, GRBM security/CAM registers, and `regRLC_FWL_FIRST_VIOL_ADDR`.
- GFX IMU block: `regGFX_IMU_*` exposes 48 C2P mailbox registers, message flags/access controls, MP1/RLC mutex and command/status registers, SOC access registers, telemetry, scratch registers, GTS offsets, PIC/IH interrupt controls, clock/reset/power controls, DPM counters, RLC RAM window, timers, fuse control, D-RAM access, and IH gasket control.
- GFX IMU PSP block: bootloader address/size and I-RAM address/data registers for PSP-side access to IMU/RLC bootload state.
- Indirect CAC/RTAVFS/SQ namespaces: `ixGC_CAC_*`, `ixSE_CAC_*`, `ixRTAVFS_REG*`, and `ixSQ_*` provide indices used behind an indirect-index/data access path rather than direct MMIO offsets.

## Control Flow

There is no runtime control flow in this chunk. The only sequencing is textual and preprocessor-level:

1. Address-block comments document the hardware address-space grouping.
2. Each direct register has a `reg...` macro followed by a `reg..._BASE_IDX` macro where present.
3. Indirect index blocks define `ix...` constants without `_BASE_IDX`.
4. The file closes with `#endif` after `sqind`, so this chunk includes the terminating include guard from the full header.

Driver control flow using these macros lives outside this file. The names imply common hardware access sequences, for example address/data indirect register pairs (`*_ADDR` plus `*_DATA`), command/status pairs (`*_COMMAND`, `*_STATUS`, `*_RESPONSE`), mailbox/message pairs, and interrupt force/clear/status triplets. This header does not enforce those sequences.

## State And Data Model

The chunk models hardware state as integer offsets, not as C state. Important state domains visible here include:

- Frequency/voltage and RTAVFS state through GRTAVFS target frequency/voltage and indirect `ixRTAVFS_REG0` through `ixRTAVFS_REG194`.
- Virtualization state through RLC GPU IOV VF enable/mask, VF doorbell status set/clear, scheduler registers, active function ID, VM busy status, SDMA busy/status registers, hypervisor semaphores, and PF/VF-safe-mode registers.
- Firmware and microcontroller state through CP/RLC/IMU ucode address/data/checksum, IRAM/DRAM/SRAM address/data windows, bootloader address/size, reset vector, and microcontroller status/control registers.
- Power-management state through RLC power gating, dynamic/static PG status, WGP status/read masks, residency counters, CGTT/ICG clock controls, DPM counters, power-brake controls, and IMU power/reset/isolation controls.
- Interrupt and synchronization state through RLC, RLCS, SPM, GFX IH, IMU PIC/IH, doorbell, semaphore, mutex, spare interrupt, and EOF interrupt registers.
- Debug/performance state through SPM, CAC accumulator indices, fixed-pattern perf counters, SQ wave debug/status indices, telemetry, scratch registers, and GRBM/PSP debug registers.

The numeric values are register offsets already normalized to the convention used by AMDGPU register helpers. The base-address comments are documentation for hardware blocks; the emitted `reg*` offsets are what consumers normally compile against.

## Dependencies

This header depends on the full include guard and earlier/later register-generation context outside this chunk. It has no `#include` directives in the researched lines.

External users likely depend on:

- AMDGPU register access helpers/macros that combine `reg*` offsets with `_BASE_IDX` values.
- Companion mask/shift headers for fields inside the registers, because this file only gives offsets.
- Generated ASIC register naming conventions shared across other `gc_11_0_*_offset.h` variants.
- Hardware documentation or generated source data that defines the meaning of each register field and the correct ordering of command/status operations.

The indirect `ix*` symbols depend on separate selector/data MMIO registers not fully described by the indirect blocks themselves. For example, `ixRTAVFS_REG*`, `ixGC_CAC_*`, and `ixSQ_WAVE_*` require the proper indirect access mechanism chosen by the caller.

## Risks

- Generated header risk: manual edits can silently break ABI-like compile-time contracts with driver code. A wrong hex offset or missing `_BASE_IDX` macro may compile but drive the wrong hardware register.
- Alias risk: several CP, GRBM, and RLC names intentionally share numeric offsets. Deduplication or "cleanup" could remove meaningful semantic aliases used by different code paths.
- Access-domain risk: direct `reg*` offsets and indirect `ix*` indices are mixed in one file. Treating an `ix*` index as a direct MMIO offset, or vice versa, would be a serious access bug.
- Privilege/security risk: many registers are hypervisor, VF/PF, PSP, secure, or firmware-loading related. Incorrect use can affect virtualization isolation, firmware boot, secure register access, or reset behavior.
- Sequencing risk: address/data, command/status, force/clear, and mailbox pairs imply ordering and polling requirements that are not encoded here.
- Boundary risk: this chunk starts mid-address-block and ends the file. A merged report must combine this with the previous chunk for the complete `gc_grtavfs_grtavfs_dec` block and with header-level context for the opening include guard and license/provenance.
- Numeric-gap risk: some sequences intentionally skip offsets, such as `ixRTAVFS_REG188` being absent while `REG187` and `REG189` are present. Filling gaps mechanically would be wrong without source-generation evidence.

## Unresolved Cross-Chunk References

- Lines 9944-9963 are the tail of `gc_grtavfs_grtavfs_dec`, whose address-block comment and initial `regGRTAVFS_*` definitions are above this chunk. The previous chunk must supply the beginning of that block.
- The include guard start, copyright/license header, and file-generation provenance are outside this chunk; only the closing `#endif` is visible here.
- Field-level meanings for every register are unresolved in this offset-only header and must be read from companion mask/shift headers or generated register specifications.
- The actual C call sites using these macros are outside this file. This chunk cannot determine which offsets are live, deprecated, firmware-only, or only used under specific ASIC/IP versions.
- The indirect access mechanism for `gccacind`, `secacind`, `grtavfsind`, and `sqind` is not defined in these lines. Consumers need cross-references to the selector/data registers and helper functions that access those index spaces.
