# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_device.c

Source group: `group-001322-62584e35749c`
Grouped report: `Docs/researches/groups/group-001322-62584e35749c_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_device.c`

Purpose: central lifecycle/orchestration file for `struct amdgpu_device`. It wires together ASIC/IP discovery, VBIOS and firmware parsing, sysfs exposure, VRAM/MMIO helpers, scheduler setup, suspend/resume, PCIe/link state handling, runtime PM mode selection, GPU reset/recovery, SR-IOV/XGMI flows, and final teardown.

Important symbols/configuration:
- Firmware/module declarations: `MODULE_FIRMWARE("amdgpu/*_gpu_info.bin")` and `amdgpu_device_parse_gpu_info_fw()` load optional per-ASIC GPU info blobs and populate `adev->gfx.config`, CU info, and optional `dm.soc_bounding_box`.
- Init-level model: `amdgpu_init_default`, `amdgpu_init_recovery`, `amdgpu_init_minimal_xgmi`, `amdgpu_set_init_level()`, `amdgpu_ip_member_of_hwini()` control which IP blocks must reach HW init in normal boot vs reset recovery vs minimal XGMI bring-up.
- Sysfs surface:
  - `pcie_replay_count`, `reg_state`, `board_info`
  - APU-only UMA group `uma/carveout` and `uma/carveout_options`
- Power/runtime PM policy: `amdgpu_device_supports_px/boco/baco/smart_shift()`, `amdgpu_device_detect_runtime_pm_mode()`, ASPM and PCIe dynamic switching policy helpers.
- Memory/register access helpers: `amdgpu_device_mm_access()`, `amdgpu_device_aper_access()`, `amdgpu_device_vram_access()`, `amdgpu_device_flush_hdp()`, `amdgpu_device_invalidate_hdp()`.
- Core bring-up/teardown:
  - Early discovery: `amdgpu_device_ip_early_init()`
  - Main init: `amdgpu_device_ip_init()`
  - Late init: `amdgpu_device_ip_late_init()`
  - Fini: `amdgpu_device_ip_fini_early()` / `amdgpu_device_ip_fini()`
  - Top-level entrypoints: `amdgpu_device_init()`, `amdgpu_device_fini_hw()`, `amdgpu_device_fini_sw()`
- Reset/recovery:
  - Soft-reset path: `amdgpu_device_ip_check_soft_reset()`, `*_pre_soft_reset()`, `*_soft_reset()`, `*_post_soft_reset()`
  - Full-reset path: `amdgpu_device_pre_asic_reset()`, `amdgpu_do_asic_reset()`, `amdgpu_device_reinit_after_reset()`, `amdgpu_device_gpu_recover()`
  - SR-IOV-specific reset: `amdgpu_device_reset_sriov()`
  - PCI AER integration: `amdgpu_pci_error_detected()`, `amdgpu_pci_slot_reset()`, `amdgpu_pci_resume()`
- Concurrency/isolation:
  - `reset_domain` governs reset serialization and in-reset state.
  - `amdgpu_device_enforce_isolation()` uses `dma_fence`/`amdgpu_sync` to serialize GFX/compute ownership across clients.
  - Multiple delayed works/work items: IB tests, gfxoff delay, XGMI reset, user queue reset.

Dependencies visible in-file:
- Linux kernel subsystems: PCI/PCIe, sysfs, runtime PM, ACPI, IOMMU, workqueues, firmware loader, notifier chain.
- DRM stack: atomic helpers, modeset helpers, scheduler, wedge events, client suspend/resume.
- AMDGPU subsystems: atombios/atomfirmware, doorbell/GMC/GFX/PSP/SMU/NBIO/MMHUB/GFXHUB IPs, RAS, XGMI, KFD, PM, user queues, virtualization, CPER, PMU, FRU, coredump, discovery tables.

Integration role:
- This file is the device-level state machine. Per-IP implementations provide callbacks through `adev->ip_blocks[i].version->funcs`; this file sequences them in the required order and inserts cross-cutting steps between phases (scratch/WB allocation after GMC, firmware load between resume phases, RAS recovery after phase 2, KFD/userq ordering around reset/suspend).
- It also translates global/module-parameter policy into per-device state: VM sizing, scheduler depths, reset method, SMU pool size, PCIe caps, virtual display setup, MCBP, isolation mode, runtime PM mode, seamless boot, ASPM.

Risks:
- High unwind complexity: many init/suspend/reset paths have multi-stage rollback; partial-failure behavior is easy to regress.
- Heavy feature gating by ASIC family, IP version, module params, SR-IOV, XGMI, APU/dGPU, passthrough, and runtime PM mode; small condition changes can alter boot/reset behavior substantially.
- Reset concurrency is delicate: `reset_domain`, work cancellation, `no_hw_access`, scheduler stop/start, and KFD/userq ordering must stay consistent.
- PCIe/VBIOS optionality matters: several flows allow missing VBIOS/firmware only under specific virtualization/multi-AID/APU conditions.
- Sysfs write path `carveout_store()` persists next-boot UMA selection; bounds/speculation hardening are present, but behavior depends on ACPI/VBIOS-provided option tables.

Study notes:
- Read this file by lifecycle, not top-to-bottom: early init -> IP init -> late init -> suspend/resume -> reset -> teardown.
- Track `adev->ip_blocks[*].status.{valid,sw,hw,late_initialized,hang}`; most sequencing decisions key off those flags.
- The most ABI/tooling-relevant exported helpers here are the sysfs interfaces, PCI AER callbacks, and device reset/recovery entrypoints.
- For reverse-engineering behavior, `AMDGPU_INIT_LEVEL_*`, `amdgpu_device_need_post()`, and the three resume/suspend phases are the main control points.
