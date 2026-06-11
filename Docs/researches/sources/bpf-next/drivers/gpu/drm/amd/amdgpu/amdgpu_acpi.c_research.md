# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_acpi.c

Source group: `group-001318-b3a22dfc9c36`
Grouped report: `Docs/researches/groups/group-001318-b3a22dfc9c36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_acpi.c`
Purpose: ACPI integration for AMDGPU, covering ATIF/ATCS firmware interfaces, SBIOS notifications, PCIe performance/power-shift requests, XCC/XCP ACPI enumeration, NUMA/TMR queries, and suspend-state helpers.

Important symbols/configuration:
- ATIF support:
  - `amdgpu_atif_call`
  - `amdgpu_atif_verify_interface`
  - notification parsing and `amdgpu_atif_handler`
  - backlight caps query via `amdgpu_atif_query_backlight_caps`
- ATCS support:
  - `amdgpu_atcs_call`
  - `amdgpu_atcs_verify_interface`
  - `amdgpu_acpi_pcie_performance_request`
  - `amdgpu_acpi_power_shift_control`
  - `amdgpu_acpi_set_uma_allocation_size`
- XCC/XCP enumeration:
  - DSM GUID `amd_xcc_dsm_guid`
  - `amdgpu_acpi_enumerate_xcc`
  - per-device/per-XCC structs `amdgpu_acpi_dev_info`, `amdgpu_acpi_xcc_info`
  - getters `amdgpu_acpi_get_tmr_info`, `amdgpu_acpi_get_mem_info`
- Lifecycle:
  - `amdgpu_acpi_detect`, `amdgpu_acpi_release`, `amdgpu_acpi_init`, `amdgpu_acpi_fini`
- Suspend helpers:
  - `amdgpu_acpi_should_gpu_reset`
  - `amdgpu_acpi_is_s3_active`
  - `amdgpu_acpi_is_s0ix_active`

Dependencies/integration:
- Heavily uses Linux ACPI core, PCI, backlight, power supply, PM runtime/suspend, and xarray.
- Integrates with display/DC backlight devices, power-management handler `amdgpu_pm_acpi_event_handler`, and PCIe power/perf controls.
- For XCC support, builds an ACPI-derived topology database keyed by SBDF and queried later by device code.

Risks:
- Global singleton state `amdgpu_acpi_priv` and global lists/xarray make this effectively driver-global, not per-device.
- ATIF/ATCS buffer parsing depends on firmware-provided lengths and packed binary layouts.
- `amdgpu_acpi_enumerate_xcc` assumes HID sequence continuity (`AMD3000` upward); missing one stops further probing.
- Notification handling overloads generic ACPI video events and must suppress them with `NOTIFY_BAD` to avoid userspace confusion.

Study notes:
- This file is the firmware-policy bridge: it does little GPU hardware programming directly but strongly influences reset, backlight, PCIe, SmartShift, UMA, and XCC topology behavior.
- The XCC DSM path is separate from classic ATIF/ATCS laptop/desktop ACPI methods.
