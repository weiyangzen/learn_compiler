# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/isp_v4_1_1.c

Source group: `group-001349-8b7ef135de66`
Grouped report: `Docs/researches/groups/group-001349-8b7ef135de66_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/isp_v4_1_1.c`
- Purpose: brings up AMD ISP 4.1.1 as an MFD-backed subdevice cluster under amdgpu, with runtime PM/genpd integration, MMIO/IRQ resource publication, and platform-data handoff to child drivers.
- Important symbols: `isp_poweroff`, `isp_poweron`, `isp_set_performance_state`, `isp_v4_1_1_hw_init/fini/suspend/resume`, `isp_v4_1_1_funcs`, and `isp_v4_1_1_set_isp_funcs`. Performance state handling only distinguishes `LOW` vs `HIGH`, with hardcoded `XCLK/ICLK=788`.
- Configuration/resources: `MODULE_FIRMWARE("amdgpu/isp_4_1_1.bin")`; interrupt source table `isp_4_1_1_int_srcid[]`; ACPI/HID-specific GPIO lookup tables for `"OMNI5C10"`; MMIO windows for main regs, PHY0, I2C0, and GPIO sensor block; 8 IRQ resources created via `amdgpu_irq_create_mapping`.
- Dependencies/integration: depends on ACPI (`amdgpu_acpi_get_isp4_dev`, `acpi_device_hid`), Linux generic PM domains, MFD hotplug device creation, software nodes, GPIO lookup tables, and amdgpu DPM APIs. It wires child devices `"amd_isp_capture"`, `"amd_isp_i2c_designware"`, and `"amdisp-pinctrl"` into the DRM device’s ISP container.
- Risks: visible cleanup omits any removal of the GPIO lookup tables and does not undo `pm_genpd_init`; failure after partial `mfd_add_hotplug_devices()` may rely on external teardown; `isp_genpd_add/remove_device()` logs and continues on non-`mfd_device` children, so unexpected children are silently skipped.
- Study notes: this file is mostly orchestration, not ISP logic. The interesting path is how amdgpu exposes ISP as a composite subsystem with shared platform data plus parent-managed suspend/resume.
