## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/iceland_sdma_pkt_open.h`
- Purpose: hardware packet definition header for Iceland SDMA; it encodes command opcodes/sub-opcodes and per-packet bitfield packing macros.
- Important symbols/config: top-level `SDMA_OP_*` and `SDMA_SUBOP_*`; then packet families such as `SDMA_PKT_COPY_*`, `WRITE_*`, `INDIRECT`, `SEMAPHORE`, `FENCE`, `POLL_REGMEM`, `TIMESTAMP_*`, `TRAP`, `NOP`. Each field has `_mask`, `_shift`, and pack macro `FOO(x)`.
- Dependencies/integration: consumed by SDMA command emitters elsewhere in amdgpu; this header is effectively part of the driver-to-firmware/hardware ABI because it describes exact dword layout seen by the engine.
- Risks/study notes: entirely macro-based and untyped, so width/shift mistakes silently generate bad packets; many fields are repeated across packet variants, so compare families by dword numbering and address fields when tracing a command stream.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ih_v6_0.c`
- Purpose: Interrupt Handler (IH) IP block implementation for OSSSYS/IH 6.0, covering ring setup, enable/disable, pointer handling, self-interrupt processing, and power/clock-gating hooks.
- Important symbols/config: `MAX_REARM_RETRY`; ring register offset setup in `ih_v6_0_init_register_offset`; ring control helpers `ih_v6_0_rb_cntl`, `ih_v6_0_doorbell_rptr`; lifecycle hooks `*_early_init`, `*_sw_init`, `*_hw_init`, `*_hw_fini`; exported block `ih_v6_0_ip_block` and function table `ih_v6_0_funcs`.
- Dependencies/integration: depends on core amdgpu IRQ/IH infrastructure (`amdgpu_ih_ring_init`, `amdgpu_irq_init`, `amdgpu_ih_decode_iv_*`), SOC15 register access macros, NBIO callbacks, and PSP register programming for SR-IOV indirect register access. Integrates as the `AMD_IP_BLOCK_TYPE_IH` implementation.
- Risks: overflow recovery in `ih_v6_0_get_wptr` advances `rptr` by 32 entries and may drop interrupts by design; SR-IOV paths can fail with `-ETIMEDOUT`; ring1 special handling (`RB_FULL_DRAIN_ENABLE`, self-IV forced wptr updates) is easy to regress.
- Study notes: main execution path is `sw_init -> init offsets/rings -> hw_init -> ih_v6_0_irq_init`; ring0 vs ring1 differences matter, especially `ENABLE_INTR`, writeback address programming, and self-interrupt scheduling via `ih_v6_0_self_irq`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ih_v6_0.h`
- Purpose: minimal declaration header exposing `ih_v6_0_ip_block`.
- Important symbols/config: `extern const struct amdgpu_ip_block_version ih_v6_0_ip_block;`.
- Dependencies/integration: included by code selecting or registering IH v6.0 support.
- Risks/study notes: no logic here; the file mainly marks the public entry point for the C implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ih_v6_1.c`
- Purpose: IH 6.1 implementation, structurally very close to v6.0, with ring management, self-IV handling, and gating hooks.
- Important symbols/config: same lifecycle and helper structure as v6.0; notable addition in `ih_v6_1_early_init` is `amdgpu_irq_add_domain(adev)`; `sw_init` uses a larger hardcoded primary IH ring (`256 * 1024`) and `PAGE_SIZE` for `ih_soft`.
- Dependencies/integration: same core dependencies as v6.0 plus IRQ domain setup. Exposes `ih_v6_1_ip_block` and `ih_v6_1_funcs`.
- Risks: this version clears overflow unconditionally in `ih_v6_1_get_wptr`, unlike v6.0’s SR-IOV special-case `ih->overflow` bookkeeping; duplicated code across versions means fixes can easily diverge.
- Study notes: compare against `ih_v6_0.c` to spot deltas rather than rereading from scratch; the comments still reference IH_V6_0 in places, which suggests copy-forward maintenance.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ih_v6_1.h`
- Purpose: declaration header for the IH 6.1 IP block entry point.
- Important symbols/config: `extern const struct amdgpu_ip_block_version ih_v6_1_ip_block;`.
- Dependencies/integration: used by version-selection code in amdgpu.
- Risks/study notes: header is intentionally trivial; all behavior is in the C file.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ih_v7_0.c`
- Purpose: IH 7.0 implementation, again following the same IH template but with version-specific register headers and a few v7.1 compatibility branches.
- Important symbols/config: `ih_v7_0_irq_init` special-cases `IP_VERSION(7, 1, 0)` for alternate `IH_CHICKEN` / ring1 client config register numbers and for retry-CAM enablement; `ih_v7_0_setup_retry_doorbell` programs `IH_DOORBELL_RETRY_CAM`; `sw_init` varies `ih_soft` ring size based on IP version.
- Dependencies/integration: depends on `amdgpu_ip_version`, SOC15 OSSSYS v7 headers, PSP indirect programming, NBIO doorbell/interrupt control, and standard amdgpu IH decode helpers. Exposed via `ih_v7_0_ip_block`.
- Risks: mixed support for 7.0 and 7.1 in one file increases branch complexity; retry-CAM state (`retry_cam_doorbell_index`, `retry_cam_enabled`) is only set on 7.1 and must stay aligned with surrounding IRQ code not shown here.
- Study notes: treat this as “v7 common plus 7.1 quirks”; the main new material versus v6.x is the alternate register map and retry-CAM setup, not the base ring mechanics.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/ih_v7_0.h`
- Purpose: declaration header for IH 7.0 support.
- Important symbols/config: `extern const struct amdgpu_ip_block_version ih_v7_0_ip_block;`.
- Dependencies/integration: public hook for the C implementation.
- Risks/study notes: no local logic.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/imu_v11_0.c`
- Purpose: Graphics 11.x IMU support for firmware loading, SRAM microcode transfer, boot/start sequencing, and programming IMU RLC RAM “golden” register tables.
- Important symbols/config: `MODULE_FIRMWARE(...)` entries enumerate expected blobs; `imu_v11_0_init_microcode`, `imu_v11_0_load_microcode`, `imu_v11_0_setup`, `imu_v11_0_start`; large `imu_rlc_ram_golden_11` and `_11_0_2` tables; exported function table `gfx_v11_0_imu_funcs`.
- Dependencies/integration: depends on amdgpu firmware helpers, DPM hook `amdgpu_dpm_set_gfx_power_up_by_imu`, GC register headers, and `imu_v11_0_3_program_rlc_ram` for IP 11.0.3. Integrates through `struct amdgpu_imu_funcs`.
- Risks: firmware/header parsing is ABI-sensitive; direct register streaming to IMU IRAM/DRAM assumes exact layout from `imu_firmware_header_v1_0`; the per-IP RLC RAM tables are large, hardware-specific, and brittle. `BUG()` in unsupported IP cases is a hard failure path.
- Study notes: split analysis into two layers: firmware lifecycle (`init/load/start`) and RLC RAM programming. `program_imu_rlc_ram` rewrites some entries dynamically from `adev->gmc`, so not every table value is literal.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/imu_v11_0.h`
- Purpose: declaration header for gfx11 IMU function table.
- Important symbols/config: `extern const struct amdgpu_imu_funcs gfx_v11_0_imu_funcs;`.
- Dependencies/integration: selected by gfx11 bring-up code.
- Risks/study notes: no logic; useful as the public contract boundary.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c`
- Purpose: gfx11.0.3-specific RLC RAM programming data and helper, split out from generic `imu_v11_0.c`.
- Important symbols/config: `imu_rlc_ram_golden_11_0_3[]` and `imu_v11_0_3_program_rlc_ram`; helper `program_rlc_ram_register_setting` mirrors the generic table-writer pattern.
- Dependencies/integration: called from `imu_v11_0_program_rlc_ram` for `IP_VERSION(11, 0, 3)`; uses the shared `struct imu_rlc_ram_golden` layout and GC 11.0.3 register definitions.
- Risks: table contents include repeated writes to the same register with different address masks, so ordering is part of the programming contract; dynamic overrides for FB/AGP-related registers again depend on runtime VRAM layout.
- Study notes: if comparing gfx11 variants, this file isolates only the changed golden sequence, not the firmware/bootstrap flow.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.h`
- Purpose: declaration header for the gfx11.0.3-specific RLC RAM programmer.
- Important symbols/config: `void imu_v11_0_3_program_rlc_ram(struct amdgpu_device *adev);`.
- Dependencies/integration: used only by the generic gfx11 IMU implementation shown here.
- Risks/study notes: trivial API surface.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/imu_v12_0.c`
- Purpose: gfx12.0 IMU support, including firmware load/start and a newer RLC RAM programming path that can remap register encodings for IMU transfer RAM.
- Important symbols/config: `TRANSFER_RAM_MASK`; firmware functions mirroring v11; `imu_rlc_ram_golden_12_0_1`; old writer `program_imu_rlc_ram_old`; new helpers `imu_v12_0_grbm_gfx_index_remap`, `imu_v12_init_gfxhub_settings`, `program_imu_rlc_ram`; exported `gfx_v12_0_imu_funcs`.
- Dependencies/integration: adds MMHUB register reads to mirror GFXHUB/MMHUB VM settings into IMU RAM programming; still uses shared firmware header format and DPM hook.
- Risks: `imu_v12_0_program_rlc_ram` currently initializes `r = -EINVAL`, `data = NULL`, `size = 0`, so the “new” table path is effectively disabled and it always falls back to the old golden table. That looks intentional-but-incomplete and is the main maintenance hazard visible here.
- Study notes: the interesting part is the format transition from structured golden entries to flat `u32` triples plus remapping logic. Also note the explicit synchronization of VM aperture registers from MMHUB rather than static constants.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/imu_v12_0.h`
- Purpose: declaration header for gfx12.0 IMU functions.
- Important symbols/config: `extern const struct amdgpu_imu_funcs gfx_v12_0_imu_funcs;`.
- Dependencies/integration: entry point used by gfx12 bring-up.
- Risks/study notes: no behavior in the header.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/imu_v12_1.c`
- Purpose: early gfx12.1 IMU support focused on microcode loading across multiple XCCs and compute-partition switching hooks.
- Important symbols/config: `MODULE_FIRMWARE("amdgpu/gc_12_1_0_imu.bin")`; `imu_v12_1_xcc_load_microcode` writes IMU IRAM/DRAM per `xcc_id`; `imu_v12_1_switch_compute_partition` calls `psp_spatial_partition`; exported `gfx_v12_1_imu_funcs`.
- Dependencies/integration: depends on `NUM_XCC`, `GET_INST(GC, xcc_id)`, PSP spatial partitioning, and shared firmware parsing helpers. Unlike v11/v12.0, this file does not expose setup/start/RLC programming hooks in the function table.
- Risks: several pieces are stubbed or partial: `imu_v12_1_init_mcm_addr_lut` is TODO, compute partitioning assumes PSP support path, and there is no visible IMU startup sequence here. That suggests integration is incomplete or delegated elsewhere.
- Study notes: key architectural shift is multi-XCC awareness. Track how `adev->gfx.num_xcc_per_xcp` and `adev->gfx.xcc_mask` flow into partition management.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/imu_v12_1.h`
- Purpose: declaration header for gfx12.1 IMU functions.
- Important symbols/config: `extern const struct amdgpu_imu_funcs gfx_v12_1_imu_funcs;`.
- Dependencies/integration: public hook for users of the gfx12.1 IMU backend.
- Risks/study notes: no internal logic.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/isp_v4_1_0.c`
- Purpose: ISP 4.1.0 integration layer that exposes the ISP block as MFD hotplug child devices with memory/IRQ resources and shared platform data.
- Important symbols/config: `isp_4_1_0_int_srcid[]` maps 8 ISP interrupt source IDs; `isp_v4_1_0_hw_init` allocates `mfd_cell`, `resource`, and `isp_platform_data`; child names are `"amd_isp_capture"`, `"amd_isp_i2c_designware"`, and `"amdisp-pinctrl"`; `isp_v4_1_0_hw_fini` tears them down.
- Dependencies/integration: depends on `amdgpu_isp`, `mfd_add_hotplug_devices`, `amdgpu_irq_create_mapping`, and MMIO base/size from `amdgpu_device`. This is a bridge from amdgpu device discovery into subdevices rather than ISP processing logic itself.
- Risks: multiple dynamic allocations with shared failure cleanup make ownership important; `rmmio_size` sanity check is minimal; all IRQ resource names are identical (`"isp_4_1_0_irq"`), which is legal but not very diagnostic.
- Study notes: the file is mainly resource plumbing. Follow the resource arrays and offsets to understand how capture, I2C, and GPIO/pinctrl are split into separate child devices.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/isp_v4_1_0.h`
- Purpose: ISP 4.1.0 public definitions for resource counts, MMIO offsets/sizes, interrupt source header inclusion, and function registration.
- Important symbols/config: `MAX_ISP410_MEM_RES`, `MAX_ISP410_SENSOR_RES`, `MAX_ISP410_INT_SRC`; offsets/sizes for PHY0, I2C0, and GPIO sensor windows; `isp_v4_1_0_set_isp_funcs`.
- Dependencies/integration: includes `amdgpu_isp.h` and ISP IRQ source definitions from `ivsrcid/isp/irqsrcs_isp_4_1.h`; used by the C file and callers wiring ISP support.
- Risks/study notes: constants here directly shape resource construction in `isp_v4_1_0.c`; mismatches with hardware layout would mis-register child devices.
