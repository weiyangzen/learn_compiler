# Chunk Research: chunk_8f1138ad8de1_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`
Line range: 4941-7416

## Scope

This chunk is a generated AMD GC 12.1.0 register-offset header slice. It contains only preprocessor constants and address-block comments: no functions, types, includes, conditionals, or executable code. The visible API surface is 1,200 register-offset macros plus 1,201 `_BASE_IDX` companion macros. The extra `_BASE_IDX` macro occurs because the range starts on `regCP_GFX_RS64_INTERRUPT0_BASE_IDX`; its matching offset macro is in the previous chunk.

The range begins inside the CP GFX RS64 address block and then covers CPWD channel/GLARB/performance blocks, RLC and RLCS blocks, PF/VF RLC access, power/security decode blocks, GFX IMU decode blocks, and the first part of SE GRBMH/PA decode metadata. It ends at `regGE_SPI_IF_SAFE_REG_BASE_IDX`, just before later PA registers and the following SQ decode block.

## APIs And Data Contract

Each hardware register exported here appears as:

- `regNAME`: a 32-bit register offset constant, expressed as a hex dword-register offset.
- `regNAME_BASE_IDX`: the address-space/base selector used by AMD register-access helpers.

Most macros in this range use `_BASE_IDX 1`, covering CPWD, RLC, PSP, power, IMU, and related privileged/XCD blocks. The final SE-local GRBMH and PA decode macros use `_BASE_IDX 0`, starting at `regGRBMH_CNTL` and continuing through `regGE_SPI_IF_SAFE_REG`.

Representative public constants include:

- CP GFX RS64 control and scratch/register windows: `regCP_GFX_RS64_INTR_EN0`, `regCP_GFX_RS64_LOCAL_INSTR_BASE_LO`, `regCP_GFX_RS64_GP0_LO0`, `regCP_GFX_RS64_DC_APERTURE0_BASE0`, and `regCP_GFX_RS64_INTERRUPT1`.
- Performance counters and selectors: `regCPG_PERFCOUNTER1_LO`, `regGRBM_PERFCOUNTER0_LO`, `regGE1_PERFCOUNTER0_SELECT`, `regRLC_SPM_PERFMON_CNTL`, and `regRLC_PERFCOUNTER0_SELECT`.
- Hypervisor/virtualization and firmware access: `regRLC_GPU_IOV_VF_ENABLE`, `regCP_HYP_PFP_UCODE_ADDR`, `regCP_MES_MIBASE_LO`, `regRLC_SAFE_MODE`, and `regGRBM_IOV_RANGE_ENABLE`.
- RLC/RLCS firmware, power, interrupt, and IMU communication registers: `regRLC_CNTL`, `regRLC_UCODE_CNTL`, `regRLC_GPM_THREAD_ENABLE`, `regRLC_RLCS_IMU_RLC_MSG_DATA0`, `regRLC_SMU_COMMAND`, and `regRLC_IMU_BOOTLOAD_SIZE`.
- GFX IMU mailboxes and controls: `regGFX_IMU_C2PMSG_0` through `regGFX_IMU_C2PMSG_47`, `regGFX_IMU_RLC_CMD`, `regGFX_IMU_PIC_INT_MASK`, `regGFX_IMU_TIMER0_CTRL0`, and `regGFX_IMU_RLC_BOOTLOADER_SIZE`.
- SE-local decode registers at the end: `regGRBMH_CNTL`, `regGRBMH_STATUS`, `regGRBMH_SYNC`, `regGE_RATE_CNTL_1`, `regCC_GC_SHADER_ARRAY_CONFIG`, and `regGE_SPI_IF_SAFE_REG`.

Consumers depend on the textual `reg...` naming convention and the numeric pairing with `_BASE_IDX`. AMDGPU code commonly token-pastes register names into accessor macros, so renaming a symbol or changing a base index is an ABI-like source compatibility change for in-tree register access code.

## Address Blocks Covered

The visible address-block comments partition the chunk as follows:

- The chunk starts inside the previous CP GFX RS64 block, continuing offsets around `0x2a01`-`0x2aac` for RS64 interrupt enables, local/data/instruction/scratch apertures, performance counters, machine/timer/general-purpose registers, instruction pointers, pending interrupts, and data-cache aperture windows.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_chdec`, base `0x33600`, defines CH/CHA/CHI/CHC arbitration, burst, credit, free-delay, override, control, and status offsets.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_glarbdec`, base `0x33c00`, mirrors that pattern for GLARB/GLARBA/GLARBI/GLARBC arbitration, burst, credit, status, and control offsets.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_perfddec`, base `0x34000`, exposes read/data-side performance counter low/high registers and latency-stat data for CP, GRBM, GE, GC EA CPWD, CHC, GLARB, RLC, GCR, and CHA families.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_perfsdec`, base `0x36000`, exposes performance counter selector/control registers, CP draw-window controls, RLC SPM perfmon ring/accumulator controls, RSPM request/return registers, and selector registers matching the data counters above.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_gdfll_xvmin_xvmin_xvmin_reg_blk`, base `0x3a014`, contributes only `regXVMIN_XVMIN_WR_DATA`.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_hypdec`, base `0x3e000`, defines RLC GPU IOV, SDMA status/busy, virtual-function doorbell, scheduler, semaphore, firmware RAM, GTS offset, pipe steering, hash, and user disable registers.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_cphypdec`, base `0x3e000`, defines CP hypervisor context range, PFP/ME/MEC/MES ucode and instruction/data-cache base/bound registers.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_grbm_hypdec`, base `0x3eea0`, defines GRBM secure-register select/data, interrupt-cookie pointer, and SE/SA remap controls.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_rlcdec`, base `0x3b000`, is the largest block in this chunk. It spans RLC core control/status, timers, interrupts, RAS/MCA, clock counters, RLCG and XT doorbells, power-gating and clock-gating controls, SRM, save/restore and firmware state, SPM delay/mask indirect registers, LX6/XT core state, SMU command arguments, and IMU bootload controls.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_rlcsdec`, base `0x3b980`, defines RLCS decode start/end markers, exception/fence/power/IOV/IH/CP/SPM/SDMA interrupt registers, general and auxiliary registers, IMU/RLC message channels, IMU RAM windows, FED status, UTCL2/SE status snapshots, and memory power controls.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pfvfdec_rlc`, base `0x2a600`, exposes PF/VF-visible RLC safe mode, SPM interrupt/status, CSIB address/length, CP scheduler/EOF interrupt, spare interrupts, and VFI command/data registers.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pwrdec`, base `0x3c000`, defines busy masks, CGTT clock controls, ICG controls, HBM/LPDDR disable registers, and GLARB/GLARBC clock-gating controls.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pspdec` and `...cp_pspdec`, both base `0x3f000`, define GC EA CPWD security maps/error control, GRBM PSP/security/IOV CAM registers, RLC firewall violation/status registers, and CP MES/MEC/GFX RS64 debug memory index/data registers.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_ch_pwrdec`, base `0x3c3b0`, defines CH/CHA/CHC clock-gating override/control registers.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_gfx_imu_cpwd_gfx_imudec`, base `0x38000`, defines GFX IMU C2P mailboxes, access controls, RLC/IMU command and status channels, scratch registers, timestamp offsets, PIC/IH interrupt controls, clock/reset/isolation controls, timers, fuse, RAM window, and fence/logging registers.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_gfx_imu_cpwd_gfx_imu_pspdec`, base `0x3fe00`, defines IMU RLC bootloader address/size and I-RAM address/data registers.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_grbmhdec`, base `0x8180`, defines GRBMH control, interface, status, FGCG, soft reset, read error, clock enable, invalid pipe, and sync registers.
- `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_padec`, base `0x8800`, begins at the end of the chunk with GE rate controls, shader-array config, SE status, and SPI safe-register metadata.

## Control Flow

There is no local control flow. Runtime behavior is provided by other AMDGPU code that includes this header and performs MMIO or indirect register access. The typical external flow is:

1. Driver code selects a block or hardware instance using the register's base index and surrounding IP discovery data.
2. A register helper macro expands a `reg...` symbol from this header into an offset and address space.
3. The driver reads, writes, or read-modify-writes the register.
4. Hardware side effects occur in the CP, RLC, RLC secure, IMU, power, PSP/security, GRBMH, or PA block.

This chunk does not define sequencing rules for firmware upload, clock/power transitions, interrupt acknowledgement, virtualization handshakes, or safe-mode entry. Those requirements must be inferred from the hardware programming model and the driver code that consumes these offsets.

## State And Semantics

The state represented here is hardware-visible register address state, not software-owned storage. Important state families visible in this range include:

- CP RS64 and CP hypervisor state: interrupt enables/status, instruction/data/local/scratch aperture bases and masks, microcode address/data windows, instruction/data cache bases and bounds, and MES/MEC debug-memory indexing.
- Performance-monitor state: counter data registers, event selectors, latency-stat selectors/data, draw-window masks, and RLC SPM ring/accumulation/RSPM state.
- RLC power/firmware state: core status/control, GPM timer/thread controls, power-gating and clock-gating controls, SRM/LX6/XT status, save/restore windows, doorbells, SMU command mailboxes, and IMU bootload address/size.
- Virtualization/security state: RLC GPU IOV scheduler and VF masks, SDMA busy/status snapshots, GRBM IOV range controls, source-ID CAMs, firewall violation registers, security maps, and user disable controls.
- IMU state: C2P message mailboxes, RLC-to-IMU and IMU-to-RLC command/status registers, scratch registers, PIC/IH interrupt controls, reset/isolation controls, timers, DPM, RAM windows, and bootloader/I-RAM registers.
- SE-local state: GRBMH control/status/reset/error/sync and early PA/GE shader-array and safe-register offsets.

Offset aliases are visible and appear intentional. Examples include `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR` at `0x5814`, `regCP_HYP_ME_UCODE_ADDR`, `regCP_ME_RAM_RADDR`, and `regCP_ME_RAM_WADDR` at `0x5816`, `regCP_MES_IC_BASE_LO` and `regCP_MES_MIBASE_LO` at `0x5850`, `regCP_MEC_DC_BASE_LO` and `regCP_MEC_MDBASE_LO` at `0x5870`, and `regRLC_GPM_STAT` and `regRLC_RLCS_GPM_STAT` at `0x4e6c`. Consumers must treat these as semantic aliases over the same offset rather than duplicate-definition errors.

## Dependencies

This header depends on the generated AMD register naming scheme used across `drivers/gpu/drm/amd/include/asic_reg`. It is normally consumed together with matching shift/mask headers for the same IP version and by AMDGPU register access macros that know how to combine an offset with a base index. The constants are not self-sufficient for hardware access because they do not encode field layout, instance selection, register protection rules, or side-effect semantics.

The address-block comments are also dependency hints: blocks with the same base address, such as `hypdec` and `cphypdec` at `0x3e000` or `pspdec` and `cp_pspdec` at `0x3f000`, expose different symbolic views into overlapping decode regions. Code generators, documentation tooling, and static analyzers should preserve block context when grouping or deduplicating symbols.

## Risks

- The chunk boundary starts with a dangling `_BASE_IDX` macro for `regCP_GFX_RS64_INTERRUPT0`; any chunk-local parser expecting offset/base pairs will report an unmatched base-index macro unless it consults the previous chunk.
- The chunk boundary ends inside the PA decode block. `regGE_SPI_IF_SAFE_REG` is complete, but subsequent PA registers such as `regGE_PA_IF_SAFE_REG` and `regPA_SU_DEBUG_CNTL` are outside this range.
- Duplicate numeric offsets are normal aliases in this header. Tools that build a one-to-one map from offset to register name can lose semantic names or incorrectly flag conflicts.
- Most macros use `_BASE_IDX 1`, but the final GRBMH/PA macros use `_BASE_IDX 0`. Blindly applying one base index to the whole chunk would misaddress SE-local registers.
- Several register names imply high-impact hardware side effects, including firmware RAM access, bootloader address/size, safe mode, power/reset/isolation controls, virtualization scheduler state, security/firewall controls, and interrupt status/clear paths. The offset header gives no access ordering or privilege constraints.
- The performance selector/data blocks are split across `perfddec` and `perfsdec`; selecting an event and reading its counter requires external code to pair the right selector, counter, and block.

## Unresolved Cross-Chunk References

- The containing CP GFX RS64 address-block comment and `regCP_GFX_RS64_INTERRUPT0` offset macro precede line 4941. This chunk only sees its `_BASE_IDX` companion and later RS64 registers.
- Additional CP/MEC RS64 interrupt-data definitions immediately precede this chunk and likely belong to the same broad command-processor register region.
- The PA decode block continues after line 7416 with additional GE/PA registers, and the SQ decode block starts after that. Any per-block summary for `gfx_se_padec` must merge this chunk with the next chunk.
- Matching bitfield shift/mask definitions are not in this offset header slice. Cross-references to field-level semantics require the corresponding `gc_12_1_0_sh_mask.h` chunk or other generated headers.
- Runtime consumers are outside this file. Confirmation of which offsets are read-only, write-only, protected, or ordered requires driver source that includes this header and the hardware spec/generator source.
