## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si.c`
Purpose: Southern Islands (SI) family common bring-up/orchestration for Tahiti, Pitcairn, Verde, Oland, and Hainan; it wires low-level register accessors, reset behavior, video capability reporting, PCIe/ASPM tuning, clock programming for UVD/VCE, golden-register programming, and IP block composition.  
Important symbols/configuration: large per-ASIC register sequences (`*_golden_registers`, `*_golden_rlc_registers`, `*_mgcg_cgcg_init`, `verde_pg_init`), `si_asic_funcs`, `si_common_ip_funcs`, `si_common_ip_block`, `si_set_ip_blocks()`, and codec tables used by `si_query_video_codecs()`.  
Dependencies/integration role: depends heavily on generated register headers (`*_d.h`, `*_sh_mask.h`), core `amdgpu` helpers/macros (`RREG32`, `WREG32`, `amdgpu_device_program_register_sequence`, IP-block add/resume/init helpers), PCI/DRM infrastructure, and sibling SI IP blocks (`gmc_v6_0`, `gfx_v6_0`, `si_dma`, `si_ih`, `si_smu`, DCE/DC, UVD/VCE).  
Risks/study notes: much of the logic is hardcoded register programming with chip-ID switches, so mistakes are board/stepping sensitive; reset support is effectively “full reset only”, many delays/polls are timeout based, and register-read exposure is intentionally whitelisted (`si_allowed_read_registers`) to avoid unsafe debug access.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si.h`
Purpose: tiny SI-family public header.  
Important symbols/configuration: `SI_FLUSH_GPU_TLB_NUM_WREG`, `si_srbm_select()`, `si_set_ip_blocks()`.  
Dependencies/integration role: included by SI implementation files to share the TLB-flush write count and top-level IP-block assembly prototype.  
Risks/study notes: minimal surface; real behavior lives elsewhere, so this file is mainly useful for tracking cross-file entry points.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si_dma.c`
Purpose: implements SI SDMA engines: ring management, IB submission, fences, VM PTE/PDE updates, copy/fill buffer helpers, IRQ handling, idle/wait hooks, and SDMA IP-block lifecycle.  
Important symbols/configuration: `sdma_offsets[]`, ring ops in `si_dma_ring_funcs`, VM helpers (`si_dma_vm_copy_pte`, `si_dma_vm_write_pte`, `si_dma_vm_set_pte_pde`), IP hooks in `si_dma_ip_funcs`, and buffer ops in `si_dma_buffer_funcs`; ring sizing is fixed at 1024 dwords in `amdgpu_ring_init()`.  
Dependencies/integration role: plugs into the amdgpu IP framework as `si_dma_ip_block`, uses fence/IB/WB/IRQ helpers from core amdgpu, and relies on `sid.h` packet encodings plus OSS register definitions for DMA control.  
Risks/study notes: packet encoding is very hardware-specific and alignment-sensitive (`emit_ib` pads to an 8-DW boundary); `soft_reset` is stubbed, power/clock gating writes are blunt register toggles, and the code assumes exactly two SDMA instances via `SDMA_MAX_INSTANCE`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si_dma.h`
Purpose: public declaration header for the SI SDMA IP block.  
Important symbols/configuration: `extern const struct amdgpu_ip_block_version si_dma_ip_block;`.  
Dependencies/integration role: lets `si.c` and other assembly points reference the SDMA IP block descriptor.  
Risks/study notes: no behavior here; any compatibility issue would come from mismatched IP-block expectations in callers.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si_enums.h`
Purpose: SI-specific constant/mask definitions used by power-management/RLC code.  
Important symbols/configuration: priority bits (`PRIORITY_*`), GFX status bits, RLC field packers/masks (`RLC_PUD`, `RLC_PDD`, `RLC_TTPD`, `RLC_MSD`), and fixed offsets like `RLC_SAVE_AND_RESTORE_STARTING_OFFSET`.  
Dependencies/integration role: shared metadata header for SI power/RLC programming paths.  
Risks/study notes: these are raw bit encodings without type safety; readers need surrounding code to understand which registers consume them.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si_ih.c`
Purpose: implements the SI interrupt handler (IH) ring: ring setup, enable/disable, wptr/rptr handling, interrupt-vector decoding, IP lifecycle, and simple soft reset.  
Important symbols/configuration: `si_ih_enable_interrupts()`, `si_ih_irq_init()`, `si_ih_get_wptr()`, `si_ih_decode_iv()`, `si_ih_ip_funcs`, and `si_ih_funcs`; vectors are decoded as 4 dwords with `client_id = AMDGPU_IRQ_CLIENTID_LEGACY`.  
Dependencies/integration role: registered as `si_ih_ip_block`, depends on `amdgpu_ih_ring_init()`, `amdgpu_irq_init()`, PCI bus mastering, and SI register definitions from `sid.h`/OSS headers.  
Risks/study notes: overflow handling advances `rptr` by 16 bytes and clears the hardware overflow bit, so debugging lost interrupts requires understanding that recovery path; decode logic is fixed-format and only fills a subset of `amdgpu_iv_entry`.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/si_ih.h`
Purpose: public declaration header for the SI IH IP block.  
Important symbols/configuration: `extern const struct amdgpu_ip_block_version si_ih_ip_block;`.  
Dependencies/integration role: used by `si.c` during IP-block assembly.  
Risks/study notes: purely declarative.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sid.h`
Purpose: massive SI hardware definition header containing register indices, masks, packet formats, offsets, and miscellaneous display/memory/PCIe constants.  
Important symbols/configuration: UPLL/VCEPLL control fields, VM invalidate registers, IH register bits, PM4 packet macros (`PACKET3`, `PACKET0`), SDMA packet macros (`DMA_PACKET`, `DMA_IB_PACKET`, `DMA_PTE_PDE_PACKET`), engine offsets (`DMA*_REGISTER_OFFSET`, CRTC/HPD/AUD offsets), and ROM/PCIe access ports.  
Dependencies/integration role: foundational ABI/tooling header for most SI C files; generated register headers cover many blocks, but `sid.h` supplies family-specific glue and packet encodings.  
Risks/study notes: this is a high-value file for reverse engineering command streams and register programming; many names are legacy-style macros, and there is little scoping or typing, so accidental misuse is easy.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sienna_cichlid.c`
Purpose: defines reset-control integration for the Sienna Cichlid ASIC, specifically mode2 reset selection, suspend/restore sequencing, async reset work, and reset-control object lifetime.  
Important symbols/configuration: `sienna_cichlid_is_mode2_default()`, `sienna_cichlid_get_reset_handler()`, `sienna_cichlid_mode2_prepare_hwcontext()`, `sienna_cichlid_mode2_restore_ip()`, `sienna_cichlid_mode2_handler`, and `sienna_cichlid_reset_init()/fini()`.  
Dependencies/integration role: depends on reset-control abstractions (`amdgpu_reset_control`, `amdgpu_reset_handler`), PSP/RLC/GFXHUB/RAS helpers, IP-block suspend/resume APIs, and DPM mode2 reset implementation.  
Risks/study notes: only mode2 is wired here; the default-mode heuristic is mostly compiled out (`#if 0` block), restore ordering is strict (GFXHUB/IH/GFX/SDMA), and failures are normalized to `-EAGAIN` after recovery attempts.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/sienna_cichlid.h`
Purpose: declaration header for Sienna Cichlid reset-control init/fini.  
Important symbols/configuration: `sienna_cichlid_reset_init()`, `sienna_cichlid_reset_fini()`.  
Dependencies/integration role: lets ASIC-specific probe/setup code install reset handling.  
Risks/study notes: thin wrapper header only.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smu_v11_0_i2c.c`
Purpose: exposes an SMU-owned DesignWare-style I2C controller as a Linux `i2c_adapter`, including controller init/fini, bus arbitration through SMU messages, transmit/receive paths, clock-gating control, and Linux adapter glue.  
Important symbols/configuration: software error codes (`I2C_*`), `I2C_X_RESTART`, timing constants (`T_I2C_POLL_US`, `I2C_MAX_T_POLL_COUNT`), low-level helpers (`smu_v11_0_i2c_enable`, `*_configure`, `*_transmit`, `*_receive`), `smu_v11_0_i2c_xfer()`, and adapter registration in `smu_v11_0_i2c_control_init()`.  
Dependencies/integration role: depends on SOC15 SMUIO register access macros, Linux I2C core, SMU DPM bus-access messages (`amdgpu_dpm_smu_i2c_bus_access`), and per-device state in `adev->pm.smu_i2c[]`.  
Risks/study notes: controller ownership is shared with SMU firmware, so lock/unlock semantics matter; STOP/RESTART behavior is explicitly managed across `i2c_msg` arrays, timeouts are jiffies-based rather than interrupt-driven, and clock gating is intentionally not restored in `fini()` because it reportedly breaks later SMU traffic.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smu_v11_0_i2c.h`
Purpose: declaration header for SMU v11 I2C adapter init/fini.  
Important symbols/configuration: `smu_v11_0_i2c_control_init()`, `smu_v11_0_i2c_control_fini()`.  
Dependencies/integration role: included by SMU/PM setup code.  
Risks/study notes: behavior is entirely in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smu_v13_0_10.c`
Purpose: reset-control implementation for SMU v13.0.10 devices, again centered on mode2 reset, with slightly newer restore requirements than Sienna Cichlid.  
Important symbols/configuration: `smu_v13_0_10_is_mode2_default()` gates default mode2 on firmware version and non-SR-IOV, `smu_v13_0_10_mode2_suspend_ip()` includes MES blocks, `smu_v13_0_10_mode2_restore_ip()` reloads IMU firmware and re-enables GFX features, and `smu_v13_0_10_mode2_handler` is the sole handler.  
Dependencies/integration role: ties together SMU/DPM reset, PSP firmware loading, RAS resume, IP-block suspend/resume, and global reset-control bookkeeping.  
Risks/study notes: restore path assumes IMU firmware entries exist in the firmware table, uses ASIC-level reset-method policy (`amdgpu_asic_reset_method(adev)`), and normalizes post-reset validation failure to `-EAGAIN` after IB ring tests.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smu_v13_0_10.h`
Purpose: declaration header for SMU v13.0.10 reset-control lifecycle.  
Important symbols/configuration: `smu_v13_0_10_reset_init()`, `smu_v13_0_10_reset_fini()`.  
Dependencies/integration role: consumed by ASIC bring-up code.  
Risks/study notes: no standalone logic.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v11_0.c`
Purpose: provides SMUIO v11 function table for ROM register offsets and ROM clock-gating state control.  
Important symbols/configuration: `smuio_v11_0_get_rom_index_offset()`, `smuio_v11_0_get_rom_data_offset()`, `smuio_v11_0_update_rom_clock_gating()`, `smuio_v11_0_get_clock_gating_state()`, exported as `smuio_v11_0_funcs`.  
Dependencies/integration role: used by higher-level amdgpu SMUIO abstraction to hide per-generation register layout.  
Risks/study notes: APU paths intentionally no-op, and clock gating only applies if `AMD_CG_SUPPORT_ROM_MGCG` is present.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v11_0.h`
Purpose: declaration header for `smuio_v11_0_funcs`.  
Important symbols/configuration: `extern const struct amdgpu_smuio_funcs smuio_v11_0_funcs;`.  
Dependencies/integration role: selected by SMUIO version dispatch.  
Risks/study notes: declarative only.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v11_0_6.c`
Purpose: same general SMUIO service layer as v11.0, but against v11.0.6 register definitions.  
Important symbols/configuration: same ROM index/data offset helpers and clock-gating state helpers, exported as `smuio_v11_0_6_funcs`.  
Dependencies/integration role: per-IP-version specialization using `smuio_11_0_6_*` headers.  
Risks/study notes: behavior is nearly identical to v11.0, so version drift is mainly in register header selection rather than algorithm changes.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v11_0_6.h`
Purpose: declaration header for `smuio_v11_0_6_funcs`.  
Important symbols/configuration: single exported function-table symbol.  
Dependencies/integration role: used by version dispatch.  
Risks/study notes: none beyond interface wiring.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v13_0.c`
Purpose: SMUIO v13 function table with ROM offsets, ROM clock-gating state, die/socket/package metadata, and host-GPU XGMI topology detection.  
Important symbols/configuration: `smuio_v13_0_get_die_id()`, `get_socket_id()`, `is_host_gpu_xgmi_supported()`, `get_pkg_type()`, plus standard ROM/CG helpers; topology interpretation is based on `regSMUIO_MCM_CONFIG`.  
Dependencies/integration role: supports higher-level topology/packaging discovery and ROM access for v13-based devices.  
Risks/study notes: package-type decoding is very heuristic (`TOPOLOGY_ID` values 0x4/0xC mean CEM, else OAM), so board-specific semantics live outside this file.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v13_0.h`
Purpose: declaration header for `smuio_v13_0_funcs`.  
Important symbols/configuration: exported SMUIO v13 function table.  
Dependencies/integration role: dispatch header.  
Risks/study notes: none.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v13_0_3.c`
Purpose: lighter SMUIO v13.0.3 specialization focused on die/socket/package-type queries.  
Important symbols/configuration: `smuio_v13_0_3_get_die_id()`, `get_socket_id()`, `get_pkg_type()`, with `PKG_TYPE_MASK` used to map to CEM/OAM/APU/UNKNOWN.  
Dependencies/integration role: version-specific function table `smuio_v13_0_3_funcs` for consumers that only need topology/package metadata.  
Risks/study notes: unlike other SMUIO variants, this one exposes no ROM offset or clock-gating helpers, so callers must tolerate a narrower capability table.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v13_0_3.h`
Purpose: declaration header for `smuio_v13_0_3_funcs`.  
Important symbols/configuration: exported function-table symbol only.  
Dependencies/integration role: version selection glue.  
Risks/study notes: none.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v13_0_6.c`
Purpose: minimal SMUIO v13.0.6 implementation exposing only ROM index/data register offsets.  
Important symbols/configuration: `smuio_v13_0_6_get_rom_index_offset()`, `smuio_v13_0_6_get_rom_data_offset()`, `smuio_v13_0_6_funcs`.  
Dependencies/integration role: provides just enough abstraction for ROM reads on this SMUIO revision.  
Risks/study notes: absence of clock-gating/topology helpers suggests either unsupported features or that they are handled elsewhere for this IP version.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v13_0_6.h`
Purpose: declaration header for `smuio_v13_0_6_funcs`.  
Important symbols/configuration: single extern.  
Dependencies/integration role: dispatch glue.  
Risks/study notes: none.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v14_0_2.c`
Purpose: SMUIO v14.0.2 helpers for ROM offsets and a 64-bit GPU clock counter reader.  
Important symbols/configuration: `smuio_v14_0_2_get_gpu_clock_counter()` reads upper/lower TSC-style registers under `preempt_disable()` and retries lower if upper changed mid-read; exported in `smuio_v14_0_2_funcs`.  
Dependencies/integration role: gives common code a stable way to sample a monotonically increasing hardware counter and access ROM registers for v14 hardware.  
Risks/study notes: correctness depends on the double-read pattern around split 64-bit registers; this is a standard hardware-counter race mitigation worth comparing against newer versions.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v14_0_2.h`
Purpose: declaration header for `smuio_v14_0_2_funcs`.  
Important symbols/configuration: exported function-table symbol.  
Dependencies/integration role: version dispatch only.  
Risks/study notes: none.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v15_0_0.c`
Purpose: SMUIO v15.0.0 helper exposing only GPU clock-counter sampling.  
Important symbols/configuration: `smuio_v15_0_0_get_gpu_clock_counter()` mirrors the v14 split-register read algorithm and is the sole member of `smuio_v15_0_0_funcs`.  
Dependencies/integration role: indicates that for this IP revision, higher layers may rely only on the counter service from SMUIO.  
Risks/study notes: notably no ROM-offset helpers here, so the function table is intentionally narrow.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v15_0_0.h`
Purpose: declaration header for `smuio_v15_0_0_funcs`.  
Important symbols/configuration: single extern.  
Dependencies/integration role: used by version-selection code.  
Risks/study notes: none.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v15_0_8.c`
Purpose: richer SMUIO v15.0.8 specialization adding ROM offsets, GPU clock counter, clock-gating-state reporting, die/socket/package metadata, and host-GPU XGMI detection.  
Important symbols/configuration: `smuio_v15_0_8_get_pkg_type()` decodes bits `0xC` into `BB` or `CEM`; `update_rom_clock_gating()` is a stub; there are commented-out helpers for Ethernet-switch and custom-HBM detection.  
Dependencies/integration role: feeds topology/package and timing information to common amdgpu layers for newer hardware.  
Risks/study notes: the no-op ROM clock-gating updater means callers cannot assume control is implemented even when state reporting exists; several topology capabilities are present but disabled with `#if 0`, hinting at evolving or uncertain hardware interpretation.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v15_0_8.h`
Purpose: declaration header for `smuio_v15_0_8_funcs`.  
Important symbols/configuration: exported function-table symbol.  
Dependencies/integration role: version dispatch glue.  
Risks/study notes: none.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v9_0.c`
Purpose: SMUIO v9 implementation for ROM register offsets and ROM clock-gating management.  
Important symbols/configuration: same pattern as later generations: `get_rom_index_offset`, `get_rom_data_offset`, `update_rom_clock_gating`, `get_clock_gating_state`, exported as `smuio_v9_0_funcs`.  
Dependencies/integration role: older SOC15-era SMUIO backend for common ROM-access/CG code.  
Risks/study notes: APU paths are excluded, and the function table is limited to ROM/CG responsibilities.

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v9_0.h`
Purpose: declaration header for `smuio_v9_0_funcs`.  
Important symbols/configuration: single exported SMUIO v9 function table.  
Dependencies/integration role: version dispatch only.  
Risks/study notes: none.
