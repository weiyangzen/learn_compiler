## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for GC 11.5.0. It contains only preprocessor constants mapping symbolic register names to numeric MMIO or indirect-register offsets, plus paired `*_BASE_IDX` macros, consistently `1` in this visible range.

Important symbol groups visible here:

- Performance counter result registers: `regTCP_PERFCOUNTER*_LO/HI`, `regGL2C_*`, `regGL2A_*`, `regGL1C_*`, `regCHC_*`, `regCB_*`, `regDB_*`, `regRLC_*`, `regRMI_*`, `regGCR_*`, `regPA_PH_*`, `regUTCL1_*`, `regGL1A_*`, `regGL1H_*`, `regCHA_*`.
- `gc_perfsdec` block at base `0x36000`: performance counter selector/control registers for CP, GRBM, GE, PA, SPI, PC, SQ/SQG, SX, GDS, TA/TD/TCP, GL cache blocks, CB/DB, RLC SPM, RMI, GCR, PA_PH, UTCL1, CHA.
- Thread trace registers: `regSQ_THREAD_TRACE_*`, including buffer base/size, masks, write pointer, status, draw/marker counters, dropped counter.
- RLC streaming/perf monitor controls: `regRLC_SPM_*`, ring base/size/pointers, mux select address/data, accumulator RAM/control/status, pause/status, RSPM request/return registers.
- GRTAVFS/RTAVFS blocks: direct registers such as `regGRTAVFS_RTAVFS_REG_ADDR`, target frequency/voltage, reset, clock/PSM control, plus indirect `ixRTAVFS_REG0` through visible `ixRTAVFS_REG194`.
- Command processor microcode/register memory access aliases: `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR` share `0x5814`; similar aliases exist for PFP/ME/MEC/MES base/bound registers.
- RLC control/status block: `regRLC_CNTL`, `regRLC_STAT`, clock counters, power-gating controls, GPM general registers, interrupts, semaphores, SPP profiling registers, residency counters, IH client status, LX6/XT core, IMU bootload controls.
- Power/clock-gating block: `regCGTT_*`, `regGFX_ICG_*`, `regICG_*`, `regSQ_*_CLK_CTRL`, covering SPI, VGT, IA, PA, SQ, SX, TA/TD, GDS, CB, GL1/GL2, TCP, UTCL1, CHC.
- Hypervisor/PSP-facing blocks: GRBM remap/security/CAM registers, SDMA status, RLC hypervisor semaphores, RLC firmware RAM/IRAM access registers, PSP debug and DM index registers.
- GFX IMU block: `regGFX_IMU_C2PMSG_0` through `_47`, access controls, IRQ/message/status registers, scratch registers, GTS offsets, PIC interrupt controls, clock/reset/DPM/RAM/core controls.
- Indirect register namespaces: `ixGC_CAC_*`, `ixSE_CAC_*`, `ixRTAVFS_*`, and start of `ixSQ_*`.

Dependencies are purely preprocessor-level: consumers include this header and use the symbolic offsets with AMDGPU register access helpers elsewhere. This chunk itself has no functions, types, includes, guards, or bitfield definitions visible.

Integration role: this file is ABI/hardware-interface critical. Driver code can refer to stable symbolic names while register access macros convert offsets and base indices into actual reads/writes. The duplicated aliases show that different driver subsystems may use different historical names for the same hardware address.

Risks:

- Offsets are hardware-contract values; a wrong hex value can cause reads/writes to unrelated GPU registers.
- Aliased definitions must remain intentionally identical; changing only one synonym would create subtle subsystem divergence.
- Some visible sequences are sparse, not continuous, so table-generation or validation code must not assume dense ranges.
- This chunk starts and ends mid-file; header guards, includes, and later `ixSQ_*` definitions are not visible.
- Formatting is mostly aligned, but `regGFX_IMU_STATUS` uses tabs; harmless for preprocessing but notable for generated-file consistency checks.

Study notes: treat `reg*` macros as MMIO register offsets grouped by address block comments, and `ix*` macros as indirect-index register IDs. The `_BASE_IDX` companion indicates which register aperture/base table entry consumers should use. For reverse engineering or driver tracing, the block comments are the best landmarks: `gc_perfsdec` for perf monitoring, `gc_rlcdec` for RLC/power management, `gc_pwrdec` for clock gating, and `gc_gfx_imu_*` for IMU firmware messaging.
