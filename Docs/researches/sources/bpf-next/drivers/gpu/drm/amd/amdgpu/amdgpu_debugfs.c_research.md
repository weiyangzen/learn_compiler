# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_debugfs.c

Source group: `group-001321-4f3e2903f879`
Grouped report: `Docs/researches/groups/group-001321-4f3e2903f879_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_debugfs.c`
Purpose: debugfs implementation for low-level AMDGPU inspection and control. It exposes MMIO/PCIe/SMC/DIDT register access, wave/GPR dumps, sensor reads, GFXOFF controls, IB preemption, forced clocks, VM info, ring tests, queue info, and blob exports.

Important symbols/configuration:
- Register access families: `amdgpu_debugfs_process_reg_op()` for legacy encoded offsets, `regs2` with ioctl-set bank state, PCIe/PCIe64, DIDT, and SMC read/write handlers.
- Wave/GPR inspection: `amdgpu_debugfs_wave_read`, `amdgpu_debugfs_gpr_read`, and `gprwave` helpers invoke `adev->gfx.funcs` callbacks after GRBM bank selection.
- `amdgpu_debugfs_gca_config_read()` emits a versioned DWORD array of GFX configuration fields; current emitted version is `5`.
- Power/sensor entries: `amdgpu_debugfs_sensor_read`, GFXOFF status/count/residency read/write helpers, `amdgpu_debugfs_sclk_set`.
- Scheduler/ring debug: `amdgpu_debugfs_test_ib_show`, `amdgpu_debugfs_ib_preempt()` and helpers for fence swapping/resubmission after IB preemption.
- Memory/VM debug: `amdgpu_debugfs_evict_vram`, `amdgpu_debugfs_evict_gtt`, `amdgpu_debugfs_vm_info_show`, per-file VM page-table info, user queue `mqd_info`.
- `amdgpu_debugfs_init()` wires everything into the DRM primary minor’s debugfs root and conditionally initializes many submodules.

Dependencies:
- Debugfs, seq_file, runtime PM, virtualization access gating, gfx bank selection helpers, DPM, TTM eviction, scheduler control, VM/task info, and many AMDGPU subsystems.

Integration role:
- Diagnostic/bring-up surface for developers and advanced operators.
- Acts as an integration hub for many smaller debugfs helpers elsewhere in the driver.

Risks:
- Many endpoints permit raw hardware register reads/writes; correctness depends on strict runtime PM, bank reset, mutex discipline, and virtualization access brackets.
- `amdgpu_debugfs_gfxoff_count_read()` handles `u64` values but increments `result`, `buf`, and `*pos` by 4 each loop, which looks inconsistent with 8-byte writes.
- Some error paths call `pm_runtime_put_autosuspend()` before all acquired locks/state are unwound; this file deserves careful auditing when modified.
- Debugfs is inherently privileged/debug-only, but bad changes can still destabilize hardware.

Study notes:
- `amdgpu_debugfs_init()` is the best map of exposed knobs.
- For register access, compare legacy `amdgpu_regs` offset encoding vs `amdgpu_regs2` ioctl-driven selection.
- Preemption debug helpers show how ring fences and pending jobs are manually recovered.
