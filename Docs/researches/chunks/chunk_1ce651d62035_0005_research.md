# Chunk Research: chunk_1ce651d62035_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_0_offset.h`  
Line range: 9920-11685

## Scope

This chunk is the final portion of the generated GC 11.0.0 register-offset header. It exposes preprocessor constants for multiple graphics-core register address blocks, ending the header at line 11685. The definitions are data-only: each direct MMIO-style `reg*` symbol is paired with a `*_BASE_IDX`, while indirect-register `ix*` symbols carry only an index value.

Major address blocks visible here:

- Continuation of an RLC register block from the prior chunk, covering RLC SERDES, GPM/SPM, SRM, RLCV/RLCP doorbells, SPP profiling, residency counters, interrupt-handler status, SPM delay indirect access, LX6/XT core control, SMU/RLC command mailboxes, and IMU bootload controls.
- `gc_rlcsdec`, base address `0x3b980`, covering RLCS decode, deep-sleep/power-gating, CP/SPM/SDMA interrupt controls, bootload status, general/auxiliary registers, IMU messaging/RAM windows, GCR data/status, and decode end.
- `gc_pfvfdec_rlc`, base address `0x2a600`, exposing PF/VF-facing RLC safe mode, SPM setup, CSIB address/length, CP scheduler/EOF interrupts, and spare interrupt registers.
- `gc_pwrdec`, base address `0x3c000`, exposing CG/ICG/CGTT clock-gating and TCC-disable offsets for many graphics units.
- `gc_hypdec`, base address `0x3e000`, exposing hypervisor/virtualization registers such as secure GRBM selectors, VF enable/masks, SDMA status, RLCV timers, GPU IOV scheduler/config/status registers, hypervisor semaphores, ucode checksum/data windows, scratch windows, pipe steering, and user-visible graphics configuration.
- `gc_pspdec`, base address `0x3f000`, exposing PSP/debug/secure access offsets for CP DM index windows, CPG/CPC debug, GRBM security/CAM aliases, and first firewall-violation address.
- `gc_gfx_imu_gfx_imudec`, base address `0x38000`, exposing GFX IMU C2P messages, access controls, RLC/IMU mailboxes, telemetry, scratch, GTS offsets, PIC/IH interrupt controls, clock/reset/power controls, timers, DPM counters, RAM windows, and gasket control.
- `gc_gfx_imu_gfx_imu_pspdec`, base address `0x3fe00`, exposing IMU RLC bootloader address/size and IMU instruction RAM windows.
- `gccacind`, `secacind`, `grtavfsind`, and `sqind`, all with base address `0x0`, exposing indirect register indices for CAC accounting/LUTs, SE CAC control, RTAVFS register slots, and SQ wave debug/state registers.

## APIs And Register Constants

The public interface is a large set of C macros consumed by AMDGPU register-access helpers. The direct register constants use `regNAME` numeric offsets and matching `regNAME_BASE_IDX` values. In this chunk all visible direct `*_BASE_IDX` values are `1`; consumers must pass both the offset and base index through the driver macros that translate ASIC register offsets into actual MMIO addresses.

The indirect register constants use `ixNAME` numeric indices. These are intended for indexed access paths rather than direct MMIO. Examples visible in this chunk include CAC accumulator selectors such as `ixGC_CAC_ACC_CP0`, RTAVFS slots `ixRTAVFS_REG0` through `ixRTAVFS_REG194`, and SQ wave debug indices such as `ixSQ_WAVE_STATUS`, `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_EXEC_LO`, and `ixSQ_WAVE_EXEC_HI`.

Several alias-style definitions map different symbolic names to the same offset:

- `regRLC_GPM_STAT` and `regRLC_RLCS_GPM_STAT` both resolve to `0x4e6b`.
- `regGRBM_CAM_INDEX` and `regGRBM_HYP_CAM_INDEX` both resolve to `0x5e10`.
- `regGRBM_CAM_DATA` and `regGRBM_HYP_CAM_DATA` both resolve to `0x5e11`.
- `regGRBM_CAM_DATA_UPPER` and `regGRBM_HYP_CAM_DATA_UPPER` both resolve to `0x5e12`.

These aliases are intentional ABI names for the same hardware locations, but they increase the risk that downstream code treats them as independent registers.

## Control Flow

There is no executable control flow in this chunk. Runtime control flow is implicit in how driver code sequences reads and writes through these offsets:

- Indexed windows such as `*_ADDR`/`*_DATA`, `*_INDEX_ADDR`/`*_INDEX_DATA`, and `*_RAM_ADDR_*`/`*_RAM_DATA_*` require callers to program an address or selector before transferring data.
- Doorbell groups follow range/control/status/data-low/data-high patterns for RLCV, RLCP, XT, and GFX IMU paths.
- Interrupt blocks follow control/status/info/force/clear/disable patterns, especially across GPM, PACE, RLCS CP/SPM/SDMA, GPU IOV, GFX IMU PIC, and IH registers.
- Power and residency controls follow paired control/event/reference counter layouts for power, clock, deep-sleep, ULV, PCC, and general residency.
- IMU/RLC/SMU command paths expose message, argument, response, status, mutex, and RAM-window registers that imply firmware-mediated request/response protocols outside this header.

Any real ordering, locking, polling, or timeout behavior lives in AMDGPU source files and register field headers, not in this offset header.

## State And Data Model

The chunk models hardware state by numeric offsets:

- RLC state: GPM general registers, SPM/UTCL1/UTCL2 controls and errors, SRM command/index windows, semaphores, safe modes, GPRs, clock counters, residency counters, and LX6/XT status/fault/interrupt registers.
- Virtualization state: RLCV/RLCP/XT doorbells, GPU IOV VF enable/mask/config/scheduler/VM-busy/status registers, hypervisor semaphores, SDMA status/busy slots, VF doorbell status set/clear, and ucode checksum/data access windows.
- Power-management state: CGTT, ICG, MGCG override, clock-control, power brake, deep-sleep allow/status, power residency, SMU clock request, and GFX IMU reset/power/clock/DPM/timer registers.
- Profiling/debug state: SPP shader profiling, SPM thread trace, GFX IH client state, PSP debug, firewall violation address, CAC accumulators, RTAVFS indexed registers, and SQ wave state/debug registers.
- Firmware/IMU state: IMU C2P messages, RLC-to-IMU and IMU-to-RLC mailboxes, telemetry, scratch registers, GTS offset pairs, bootloader address/size, RAM windows, mutexes, and fence logging.

The sequential register arrays encode fixed hardware layouts: e.g. `regGFX_IMU_C2PMSG_0` through `_47`, `ixRTAVFS_REG0` through `_194`, `ixGC_CAC_ACC_*` unit counters, and repeated SDMA status/busy slots. Sparse numbering and missing members are significant and must not be compacted.

## Dependencies

This header depends on the surrounding AMDGPU register-access convention:

- Direct `reg*` offsets are used with macros/functions that know the base index and register-space mapping for GC 11.0.0.
- `ix*` indices depend on indirect access helpers for address blocks like `sqind`, `gccacind`, `secacind`, and `grtavfsind`.
- Bit meanings, masks, and shifts are not defined here; they are expected in matching `*_sh_mask.h` headers or hardware documentation.
- Runtime users are in AMDGPU generation-specific code. A visible cross-file example is SQ wave dumping in `gfx_v11_0.c`, which reads `ixSQ_WAVE_*` indices through `wave_read_ind`; similar names are also used by other GFX generations.
- Firmware protocols for RLC, RLCS, IMU, SMU, PSP, PACE, and GPU IOV are external to this chunk. This file only provides numeric addresses for those protocols.

## Risks

- Generated-header churn can silently break low-level hardware access if an offset or `*_BASE_IDX` is changed without matching ASIC documentation.
- Alias registers may lead to duplicated writes or mistaken assumptions that two symbolic names represent independent hardware state.
- Indexed address/data pairs are easy to misuse: writing data before setting the address, using the wrong indirect aperture, or racing another caller can corrupt access.
- Security and virtualization registers in `gc_hypdec`/`gc_pspdec` are high impact. Incorrect writes could affect VF isolation, secure GRBM routing, firewall reporting, or privileged CAM state.
- Power/clock/reset controls are timing-sensitive. Direct register writes must respect firmware ownership, safe-mode requirements, and polling/timeouts defined elsewhere.
- Arrays with gaps or non-monotonic presentation, such as timer compare registers missing `_CMP2` and GPU IOV scheduler registers ordered `_0`, `_3`, `_1`, `_2`, should be preserved exactly.
- The header closes at line 11685. Any generated regeneration or merge conflict that drops this final `#endif` would break all include users.

## Unresolved Cross-Chunk References

- Lines before 9920 contain the beginning of the RLC address block and define earlier SERDES, power-gating, doorbell, and clock registers that this chunk continues.
- Field-level masks and shifts for every offset are outside this chunk, so register semantics cannot be fully decoded here.
- The high-level initialization, reset, power-management, interrupt, virtualization, and debug sequences that use these constants are outside this header.
- The source generator or canonical hardware register database is not present in the chunk, so the intended ownership of aliases and sparse arrays cannot be verified locally.
