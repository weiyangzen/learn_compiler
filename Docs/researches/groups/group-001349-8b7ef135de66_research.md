## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/isp_v4_1_1.c`
- Purpose: brings up AMD ISP 4.1.1 as an MFD-backed subdevice cluster under amdgpu, with runtime PM/genpd integration, MMIO/IRQ resource publication, and platform-data handoff to child drivers.
- Important symbols: `isp_poweroff`, `isp_poweron`, `isp_set_performance_state`, `isp_v4_1_1_hw_init/fini/suspend/resume`, `isp_v4_1_1_funcs`, and `isp_v4_1_1_set_isp_funcs`. Performance state handling only distinguishes `LOW` vs `HIGH`, with hardcoded `XCLK/ICLK=788`.
- Configuration/resources: `MODULE_FIRMWARE("amdgpu/isp_4_1_1.bin")`; interrupt source table `isp_4_1_1_int_srcid[]`; ACPI/HID-specific GPIO lookup tables for `"OMNI5C10"`; MMIO windows for main regs, PHY0, I2C0, and GPIO sensor block; 8 IRQ resources created via `amdgpu_irq_create_mapping`.
- Dependencies/integration: depends on ACPI (`amdgpu_acpi_get_isp4_dev`, `acpi_device_hid`), Linux generic PM domains, MFD hotplug device creation, software nodes, GPIO lookup tables, and amdgpu DPM APIs. It wires child devices `"amd_isp_capture"`, `"amd_isp_i2c_designware"`, and `"amdisp-pinctrl"` into the DRM device’s ISP container.
- Risks: visible cleanup omits any removal of the GPIO lookup tables and does not undo `pm_genpd_init`; failure after partial `mfd_add_hotplug_devices()` may rely on external teardown; `isp_genpd_add/remove_device()` logs and continues on non-`mfd_device` children, so unexpected children are silently skipped.
- Study notes: this file is mostly orchestration, not ISP logic. The interesting path is how amdgpu exposes ISP as a composite subsystem with shared platform data plus parent-managed suspend/resume.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/isp_v4_1_1.h`
- Purpose: small interface/constant header for ISP 4.1.1 support.
- Important symbols: `MAX_ISP411_MEM_RES`, `MAX_ISP411_INT_SRC`, offset/size constants for PHY0/I2C0/GPIO sensor windows, and `isp_v4_1_1_set_isp_funcs`.
- Dependencies: includes `amdgpu_isp.h` and `ivsrcid/isp/irqsrcs_isp_4_1.h`, so this header bridges generic ISP support with IP-version-specific IRQ source IDs.
- Integration role: defines the resource layout consumed by `isp_v4_1_1.c` when constructing MFD child resources.
- Risks/study notes: no structure definitions here; all behavioral meaning comes from the .c file and referenced shared ISP types.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v1_0.c`
- Purpose: first-generation JPEG decode ring driver for amdgpu, handling ring programming, IB submission, fence/trap emission, interrupt processing, and a narrow command parser.
- Important symbols: `jpeg_v1_0_decode_ring_*` helpers, `jpeg_v1_0_start`, `jpeg_v1_0_sw_init`, `jpeg_v1_dec_ring_parse_cs`, `jpeg_v1_0_decode_ring_vm_funcs`, and `jpeg_v1_0_irq_funcs`.
- Configuration/protocol: hand-assembles `PACKETJ` command streams, including special register-window handling for certain external register ranges; `emit_frame_size`/`emit_ib_size` encode ABI expectations for scheduler sizing; fence logic writes GPCOM registers plus a trap packet.
- Dependencies/integration: relies on SOC15 register macros, `amdgpu_ring`, `amdgpu_irq_add_id`, fence processing, VM flush helpers, and VCN power-management helpers (`vcn_v1_0_set_pg_for_begin_use`, `vcn_v1_0_ring_end_use`). It plugs into `adev->jpeg.inst->ring_dec`.
- Risks: parser is very restrictive and rejects anything outside a small allowlist; `begin_use` waits on VCN decode/encode rings and shares a workaround mutex, so JPEG scheduling is coupled to VCN state; patch-ring setup writes far ahead in the ring buffer and depends on scheduler submission sizing.
- Study notes: this version is the most self-contained view of the JPEG packet protocol. Later generations reuse the same conceptual ring contract but move toward shared helpers and newer register layouts.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v1_0.h`
- Purpose: declarations and parser constants for JPEG v1.0.
- Important symbols: lifecycle entry points `jpeg_v1_0_early_init/sw_init/sw_fini/start`; parser register allowlist constants such as `JPEG_V1_REG_RANGE_START/END`, BAR registers, context registers, and soft reset register.
- Integration role: the constants are consumed directly by `jpeg_v1_dec_ring_parse_cs` to validate userspace-submitted packets.
- Risks/study notes: this header is part of the command-stream ABI surface for v1.0 because the parser’s accepted register space is encoded here.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v2_0.c`
- Purpose: JPEG IP block implementation for v2.0, with full amdgpu IP lifecycle hooks, ring setup, doorbell support, power/clock gating, idle detection, reset handling, and register-dump support.
- Important symbols: `jpeg_v2_0_ip_funcs`, `jpeg_v2_0_dec_ring_vm_funcs`, `jpeg_v2_0_start/stop`, `jpeg_v2_0_set_powergating_state`, `jpeg_v2_0_ring_reset`, and the `jpeg_reg_list_2_0[]` dump list.
- Configuration: uses one JPEG instance/one ring, assigns doorbell index from `adev->doorbell_index.vcn.vcn_ring0_1`, sets `jpeg_pitch` internal/external register mappings, and advertises reset capabilities via sysfs mask initialization.
- Dependencies/integration: depends on generic JPEG helpers (`amdgpu_jpeg_sw_init/resume/suspend`, reg dump, sysfs reset mask), SOC15 register access, VCN 2.0 IRQ source IDs, amdgpu DPM, and MMHUB VM flush helpers. Exported as `jpeg_v2_0_ip_block`.
- Risks: power-gating transitions are stateful and only partly guarded by status checks; clock-gating enable/disable directly twiddles several gate bits and assumes idleness; ring reset restarts the entire JPEG block, not just ring state.
- Study notes: this file becomes the template for later generations: common IP block lifecycle around a single decode ring plus reusable ring function patterns.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v2_0.h`
- Purpose: internal register-offset constants and exported helpers for JPEG v2.0 ring packet emission.
- Important symbols: many `*_INTERNAL_OFFSET` constants, `JRBC_DEC_EXTERNAL_REG_WRITE_ADDR`, ring emission helper prototypes, and `jpeg_v2_0_ip_block`.
- Integration role: later JPEG versions reuse several `jpeg_v2_0_dec_ring_*` helpers instead of reimplementing packet encoders.
- Risks/study notes: these constants define the packet-addressing ABI expected by shared ring emit code.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v2_5.c`
- Purpose: extends JPEG support for v2.5/v2.6, including multi-instance hardware, harvesting detection, per-instance rings/interrupts, and v2.6 RAS poison handling.
- Important symbols: `jpeg_v2_5_early_init`, `jpeg_v2_5_sw_init`, `jpeg_v2_5_start/stop`, `jpeg_v2_5_ring_reset`, `jpeg_v2_5_dec_ring_vm_funcs`, `jpeg_v2_6_dec_ring_vm_funcs`, `jpeg_v2_6_ras_hw_ops`, and both exported IP blocks.
- Configuration: `JPEG25_MAX_HW_INSTANCES_ARCTURUS=2`; instance availability comes from `mmCC_UVD_HARVESTING`; doorbell index increments by `8 * i`; MMHUB choice depends on UVD IP version; ALDEBARAN selects the v2.6 ring start/end packets.
- Dependencies/integration: layers on top of shared JPEG init/suspend/resume paths and reuses v2.0 packet emission helpers. Adds per-instance IRQ routing by client ID (`SOC15_IH_CLIENTID_VCN`/`VCN1`) and optional JPEG RAS plumbing.
- Risks: global `adev->jpeg.cur_state` gates all instances together; `hw_fini` calls power-gating state change inside a per-instance loop, so state tracking is coarse; RAS poison support exists only for selected IP version paths.
- Study notes: key evolution points are instance harvesting, `ring->me` as instance selector, and partial specialization of only the deep-sleep start/end packets for v2.6.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v2_5.h`
- Purpose: minimal interface header for JPEG v2.5/v2.6.
- Important symbols: `enum amdgpu_jpeg_v2_6_sub_block` and exports for `jpeg_v2_5_ip_block` / `jpeg_v2_6_ip_block`.
- Integration role: supports RAS poison-status queries by naming the JPEG sub-blocks.
- Study notes: almost all behavior is in the `.c`; this header mainly exposes versioned block descriptors.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v3_0.c`
- Purpose: JPEG v3.0 IP block support, structurally similar to v2.0 but with updated harvesting checks and static power-gating behavior.
- Important symbols: `jpeg_v3_0_ip_funcs`, `jpeg_v3_0_dec_ring_vm_funcs`, `jpeg_v3_0_start/stop`, `jpeg_v3_0_disable_static_power_gating`, and `jpeg_v3_0_ring_reset`.
- Configuration: one instance/one ring; harvesting is skipped for UVD IP versions `3.1.1/3.1.2` but enforced otherwise; uses doorbells and shared v2.0 packet emit helpers.
- Dependencies/integration: generic JPEG sw/init paths, SOC15 register access, DPM enable/disable, sysfs reset mask, and VCN 2.0 JPEG IRQ IDs.
- Risks: `set_powergating_state` formatting suggests minimal review; static power-gating toggles both anti-hang and PG mode bits, so sequencing mistakes would be costly; reset still restarts the whole block.
- Study notes: this is mostly a maintenance-generation port; compare it against v2.0 to see what changed in gating semantics vs what stayed reusable.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v3_0.h`
- Purpose: export-only header for the v3.0 IP block descriptor.
- Important symbols: `jpeg_v3_0_ip_block`.
- Integration role: allows amdgpu’s IP discovery tables to reference this version.
- Study notes: no ring or register constants live here; reuse comes from older shared headers.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0.c`
- Purpose: JPEG v4.0 support with SR-IOV-specific MMSCH initialization and RAS poison query support.
- Important symbols: `jpeg_v4_0_start_sriov`, `jpeg_v4_0_hw_init`, `jpeg_v4_0_set_powergating_state`, `jpeg_v4_0_ring_reset`, `jpeg_v4_0_ras_hw_ops`, and `jpeg_v4_0_ip_block`.
- Configuration: one instance/one ring; VF mode changes doorbell index and bypasses normal power-gating transitions; MMSCH init table programs only ring base/size registers for VF setup.
- Dependencies/integration: depends on `mmsch_v4_0` structures/macros, SR-IOV checks, generic JPEG RAS framework, shared v2.0 ring helpers, and VCN 4.0 IRQ IDs.
- Risks: VF path sets `cur_state` to ungated unconditionally and avoids normal gating logic; MMSCH init validates both mailbox response and header status, but timeout/error handling is delicate; RAS enablement is conditional and late.
- Study notes: this is the first visible split between PF-style direct hardware init and VF-style scheduler-mediated init.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0.h`
- Purpose: small header for JPEG v4.0 exports and poison sub-block naming.
- Important symbols: `enum amdgpu_jpeg_v4_0_sub_block` and `jpeg_v4_0_ip_block`.
- Integration role: supports RAS poison-status reporting and IP block registration.
- Study notes: no behavior here beyond naming.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_3.c`
- Purpose: major expansion for JPEG v4.0.3 with multiple JRBC decode rings per instance, per-ring doorbells, SR-IOV MMSCH setup, RRMT-aware register normalization, richer RAS, and per-core reset.
- Important symbols: `jpeg_v4_0_3_dec_ring_*`, `jpeg_v4_0_3_start_jrbc`, `jpeg_v4_0_3_core_stall_reset`, `jpeg_v4_0_3_process_interrupt`, `jpeg_v4_0_3_ras_hw_ops`, `jpeg_v4_0_3_ras_late_init`, and `jpeg_v4_0_3_ip_block`.
- Configuration: `adev->jpeg.num_jpeg_rings = AMDGPU_MAX_JPEG_RINGS_4_0_3`; source-ID table covers JPEG0..JPEG7 decode traps; `ring->me` selects JPEG instance and `ring->pipe` selects JRBC core; external register accesses may normalize offsets unless `RRMT_ENABLED`.
- Dependencies/integration: uses MMSCH v4.0.3 VF init tables, per-AID instance mapping, writeback-backed doorbell wptr reads, ACA/RAS integration, poison IRQs, and shared JPEG helper layers.
- Risks: `jpeg_v4_0_3_is_idle` initializes `ret` to `false`, so the visible logic will always report non-idle; `wait_for_idle` accumulates with `ret &= ...` from zero, also suspicious; `set_irq_funcs` updates `adev->jpeg.inst->irq.num_types` repeatedly on the first instance only; these visible patterns look bug-prone.
- Study notes: this is the most complex file in the set. Focus on three axes: multi-ring addressing (`pipe` offset math), VF init table generation, and RAS/ACA plumbing.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_3.h`
- Purpose: internal-offset/prototype header for JPEG v4.0.3 multi-ring packet emission plus RAS sub-block naming.
- Important symbols: many `reg..._INTERNAL_OFFSET` constants, `JRBC_DEC_EXTERNAL_REG_WRITE_ADDR`, `enum amdgpu_jpeg_v4_0_3_sub_block`, emission helper prototypes, and `jpeg_v4_0_3_ip_block`.
- Integration role: defines the packet-encoding address space used by v4.0.3 ring functions and by v5.0.0, which reuses several helpers.
- Study notes: this header is effectively part of the ring ABI for newer JPEG generations.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_5.c`
- Purpose: JPEG v4.0.5/4.0.6 support with optional DPG mode, multi-instance handling, and poison interrupt handling folded into the main IRQ path.
- Important symbols: `jpeg_v4_0_5_start/stop`, `jpeg_v4_0_5_start_dpg_mode`, `jpeg_engine_4_0_5_dpg_clock_gating_mode`, `jpeg_v4_0_5_process_interrupt`, `jpeg_v4_0_5_ring_reset`, and `jpeg_v4_0_5_ip_block`.
- Configuration: instance count comes from UVD IP version (`4.0.5` => 1, `4.0.6` => 2); one ring per instance; DPG mode uses indirect SRAM optionally and skips ring test; doorbell index advances by `8 * i`.
- Dependencies/integration: shared JPEG sw lifecycle, SOC15 DPG-mode register write helpers, DPM, sysfs reset mask, and VCN 4.0 IRQ source IDs. Poison events are dispatched via `amdgpu_jpeg_process_poison_irq`.
- Risks: `hw_init` explicitly skips ring testing under DPG, reducing validation coverage; poison IRQs are added into `inst[i].irq` rather than a separate RAS IRQ object; `wait_for_idle` returns after the first active instance only.
- Study notes: compared with v4.0, this version’s main novelty is the DPG path and per-instance scaling for 4.0.6 hardware.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v4_0_5.h`
- Purpose: minimal export header for JPEG v4.0.5.
- Important symbols: `enum amdgpu_jpeg_v4_0_5_sub_block` and `jpeg_v4_0_5_ip_block`.
- Integration role: supports external registration and sub-block naming.
- Study notes: no packet or register constants here; behavior is fully in the `.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_0.c`
- Purpose: JPEG v5.0.0 support with DPG-aware startup and reuse of v4.0.3 ring packet emit helpers.
- Important symbols: `jpeg_v5_0_0_start/stop`, `jpeg_v5_0_0_start_dpg_mode`, `jpeg_engine_5_0_0_dpg_clock_gating_mode`, `jpeg_v5_0_0_ring_reset`, `jpeg_v5_0_0_dec_ring_vm_funcs`, and `jpeg_v5_0_0_ip_block`.
- Configuration: one instance/one ring, doorbell-backed; if `AMD_PG_SUPPORT_JPEG_DPG` is set, startup uses SRAM programming and ring test is skipped; `emit_frame_size` is slightly larger than older versions because it reuses v4.0.3 fence helpers.
- Dependencies/integration: generic JPEG helper stack, SOC15 plus SOC24 DPG write helpers/macros, VCN 5.0 IRQ IDs, and v4.0.3 ring packet emission functions for IB/fence/VM flush/start/end.
- Risks: DPG path calls `jpeg_v5_0_0_enable_power_gating()` before enabling PG mode, so naming is counterintuitive and worth tracing carefully; no poison/RAS handling is visible here; block-wide reset still fully restarts JPEG.
- Study notes: this file is mostly a power-management update over prior single-ring generations, not a new ring protocol.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_0.h`
- Purpose: tiny header for v5.0.0 export plus DPG SRAM register IDs.
- Important symbols: `vcnipJPEG_CGC_GATE`, `vcnipJPEG_CGC_CTRL`, `vcnipJPEG_SYS_INT_EN`, `vcnipUVD_NO_OP`, `vcnipJPEG_DEC_GFX10_ADDR_CONFIG`, and `jpeg_v5_0_0_ip_block`.
- Integration role: provides the SOC24 DPG programming constants used by `jpeg_v5_0_0_start_dpg_mode`.
- Study notes: these constants matter only for the indirect/direct DPG register programming path.
