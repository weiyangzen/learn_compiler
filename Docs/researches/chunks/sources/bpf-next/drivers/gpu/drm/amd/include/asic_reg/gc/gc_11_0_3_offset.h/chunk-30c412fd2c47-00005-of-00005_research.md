## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`

This chunk is a generated-style AMD GPU register offset header for GC 11.0.3. It defines numeric MMIO/register offsets and indirect-register indices as C preprocessor macros, grouped by hardware `addressBlock` comments. Each normal register has a paired `*_BASE_IDX` macro, almost always `1`, indicating the register aperture/base index used by AMDGPU register access helpers.

Important visible register groups:

- `gc_grtavfs_*` / `grtavfsind`: RTAVFS/GRTAVFS controls, target frequency/voltage, soft reset, clock control, and indirect `ixRTAVFS_REG0` through `ixRTAVFS_REG194` with a visible gap at `REG188`.
- `gc_hypdec`, `gc_cphypdec`, `gc_grbm_hypdec`, `gc_gcvmsharedhvdec`: virtualization/hypervisor-facing GC, RLC, CP, GRBM, VM framebuffer-size/offset, VF doorbell/status, scheduling, semaphore, ucode, checksum, and pipe-steering registers.
- `gc_rlcdec` and `gc_rlcsdec`: large RLC/RLCS register maps covering firmware control, timers, interrupts, power gating, clock counters, doorbells, SRM, SPM/SPP profiling, IMU bootload/messaging, residency counters, and exception/status registers.
- `gc_pfvfdec_rlc`: PF/VF-facing RLC safe mode, SPM, scheduler, EOF, spare interrupt, and pace/RLCV interrupt registers.
- `gc_pwrdec`: graphics clock/power gating controls for shader, cache, geometry, CP, RLC, GL1/GL2, PH, CHC/CHCG, and related blocks.
- `gc_pspdec`: PSP/security/debug-facing CP/GRBM/RLC firewall and CAM registers.
- `gc_gfx_imu_*`: GFX IMU message, telemetry, interrupt, timer, reset, RAM, bootloader, and RLC interaction registers.
- `gccacind`, `secacind`, `sqind`: indirect index constants for CAC accounting/LUT/perf counters, SE CAC, and SQ wave debug state.

Dependencies are entirely preprocessor-level: consumers include this header to pass symbolic offsets into AMDGPU register access macros/functions. This file does not define bit fields, masks, structs, functions, or behavior; semantic interpretation depends on companion headers and driver code not present in the chunk.

Integration role: this is ABI/binary-tooling-relevant hardware metadata. Driver initialization, firmware loading, virtualization, debug, profiling, clock/power management, and register dumping code can depend on these exact constants matching the GC 11.0.3 hardware spec.

Risks:

- Incorrect numeric offsets can cause reads/writes to the wrong hardware register, with failures ranging from bad telemetry to hangs or security/virtualization breakage.
- Aliased macros are intentional-looking in places, e.g. `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR` both map to `0x5814`; tooling should not assume one name per offset.
- The chunk begins mid-definition (`_WR_DATA ... 0x4b01`), so this is not a complete-file view.
- Indirect `ix*` constants are not MMIO offsets in the same sense as `reg*` macros; mixing access paths would be a common study/implementation error.

Study notes: read this as a map, not executable logic. The useful structure is the `addressBlock` grouping plus name prefixes: `reg*` are direct register offsets with base indices, while `ix*` are indirect indices selected through address/data register pairs elsewhere in the driver.
